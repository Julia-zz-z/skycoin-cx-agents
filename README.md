# skycoin-cx-agents

CX ports of three micro agents written in C for microcontrollers, cx-agent,
an agent of our own written in CX, and their tests, tools, a coding benchmark
and a terminal UI.

- femtoclaw, a port of manjunathshiva/femtoclaw
- mimiclaw, a port of memovai/mimiclaw
- zclaw, a port of tnm/zclaw

Each port is self-contained: its folder holds every file it runs, and no
folder is shared between agents, even where two ports hold identical files
(femtoclaw-cx and mimiclaw-cx have 85 in common). Each port behaves byte for
byte like its C original. The tests run the C and the CX side by side and
compare every model request and every output.
The agents never hold an API key. They send Anthropic format requests to
backendstore, which holds the key and talks to the provider.

[microagents-guide.txt](microagents-guide.txt) says how to install, set up
and run them. [microagents-cx.tools/README.md](microagents-cx.tools/README.md)
is the full reference.

## Quick start

Needs Go 1.27.4 or newer, make, a C compiler and libcjson.

```
git clone https://github.com/skycoin/skycoin-cx-agents
cd skycoin-cx-agents
make cx tools     # cx at the version go.mod pins, backendstore, codingbench
make test         # every agent test on native cx
make test-wasm    # the same on cx.wasm under Node
make test-tui     # each agent through the TUI
```

`make help` lists every target. `CX=/path/to/cx` or
`SKYCOIN_CX_DIR=/path/to/skycoin-cx` tests another cx.

## Layout

Every folder sits at the root and holds only files, named `NAME-LANGUAGE`,
with `.test` for its tests and `.tools` for what builds and runs them. The
files of each agent folder are named `n0001-name` in import order, and its
`FILES.txt` says in one sentence what each file holds.

```
femtoclaw-c/ femtoclaw-cx/ femtoclaw-cx.app/ femtoclaw-cx.test/ femtoclaw-cx.tools/
mimiclaw-c/  mimiclaw-cx/  mimiclaw-cx.app/  mimiclaw-cx.test/  mimiclaw-cx.tools/
zclaw-c/     zclaw-cx/     zclaw-cx.app/     zclaw-cx.test/     zclaw-cx.tools/
microagents-cx.test/     provider and memoizing tests
microagents-cx.tools/    run-tests.sh, the CX test runner, backendstore and codingbench (Go)
codingbench-cx/          the coding benchmark tasks
codingbench-cx.test/     scripted stub runs, replayed by the tests
codingbench-cx.results/  live model runs, outside the Go module download
imagebench-cx/           the image tasks (codingbench -task-set imagebench-cx)
imagebench-cx.tools/     draws the test images of the image tasks
agenttrace-go/           the NDJSON trace of a run and its line diff (Go)
modelstub-go/            the deterministic stub model of backendstore stub (Go)
cx-agent-cx/ cx-agent-cx.test/ cx-agent-cx.tools/
cxtui-cx/ cxtui-cx.*/    the terminal UI that drives an agent
modelbackend-go/         provider forwarding, translations, store key and prices (Go)
agent-server-main-go/    the agent server: HTTP API, runs, keys, sandboxes, history
agent-server-cli-main-go/ its CLI, every operation one API call
agent-server-api-go/     the API types, error codes, routes and Go client
agent-server-webgui-main-go/ the web GUI, Go js/wasm on the same API
```

[agent-server-main-go/README.md](agent-server-main-go/README.md) says how to run
agents in sandboxes with the server, its CLI and its GUI.

The `.app` folders hold the overrides the app hosts use (the Android app in
skycoin/skycoin-cx-playground-android).

The Go module is `github.com/skycoin/skycoin-cx-agents`. A front end that
needs the agent folders can require it and find them with
`go list -m -f '{{.Dir}}' github.com/skycoin/skycoin-cx-agents`.

This history was split out of skycoin/skycoin-cx-playground-android.
References such as `(skycoin/skycoin-cx-playground-android#62)` in commit
messages point at pull requests there.

## cx-agent

cx-agent is a coding agent of our own in CX. It uses the three ports as a
reference but not as a model for its structure. It takes the arguments of
femtoclaw (`++task`, `++host-calls=live|record|replay`, `++recording-file`, `++model-backend-url`,
`++host-client-command`, `++code-tools-enabled`, `++code-tool-command`, `++transcript-file`, `++round-timings-file`,
`++replay-file-writes`) and writes the same tape, so codingbench, the record and replay
scripts and the TUI run it unchanged. Its tools are `get_current_time`,
`read_file`, `write_file`, `edit_file`, `list_dir`, and `run_cx` and `check`
with `++code-tools-enabled`.

```
cx --enable=file,net,osproc cx-agent-cx ++task="Write /spiffs/hello.cx" ++model-backend-url=http://127.0.0.1:18080 ++host-client-command=build/microagents/backendstore
codingbench -mode record -scripted -run NAME -agents cx-agent ...
sh cxtui-cx.tools/run.sh cx-agent
```

One `AgentState` holds all of the agent's state in RAM; no state lives
outside it. Three parts work on it:

- The execution core, the `agentExecution` steps of the root loop and
  `AgentExecutionState`, decides what the agent does next.
- The recording, `AgentRecording`, holds every host call and its result.
  Record mode appends to it and replay mode answers from it and stops at
  the first difference.
- The storage, `agentStorageLoad` and `agentStorageSave`, is the only code
  that loads or saves state: the recording, the inbound file, the `++clock-override-file`
  values, the round timings and the transcript. It saves once, at the end
  of a run.

Every file operation goes through `AgentFileSystem`, the file driver held
in `AgentState`. Its backing is chosen at start; disk is the only backing
today. A host call is any operation on the world outside the agent: the
clock, a file, a listing, the next inbound message, a model request or a
code tool. `HostCallMode` chooses whether each is made live, made and
recorded, or replayed from the recording, and `HostCallKind` names the kind
of host call on each line of the recording.

The other parts of `AgentState` are named with the `Agent` prefix and hold
fixed arrays of plain values, sized once:

| Part | What it holds |
|---|---|
| `AgentClock` | the stand-in times of `++clock-override-file` |
| `AgentWorkspace` | the file host calls of the tools on /spiffs, and `FileAccessEntry`, a log of them |
| `AgentChatUserRequestQueue` | `AgentChatUserRequest`, the requests people sent to the agent |
| `AgentConversation` | `AgentModelConversationEntry`, the conversation as typed messages |
| `AgentBuiltinToolSet` | `AgentBuiltinToolDefinition` and `AgentBuiltinToolCall`, arguments decoded once |
| `AgentModelExchange` | the request prefix and every message, encoded once, the reply parse state and `ModelRoundTiming` |
| `AgentChatReplyQueue` | `AgentChatReply`, the replies |

Every file of `cx-agent-cx` holds one function, one type with its methods, or
one constant group, and is named `n0001-name.cx` in import order. A str that
carries meaning is held in a one-field struct named for what it holds, such as
`AgentChatUserRequestText` or `AgentFileSystemPathSandboxText`, as CX takes no
`type X str`. Only the text helpers work on plain str.

`main` in `n0100-agent-main.cx` polls input, sends a model request, parses and
applies the reply, runs the tools, queues the reply, and renders. Each step
acts only in its own phase. The terminal UI runs the same steps inside its
loop for one typed request. The execution loops dispatch tools by integer kind.

`AgentModelExchange` keeps the system prompt and tool schemas escaped once at
startup and each conversation entry encoded once as the agent adds the entry.
The execution loops call `agentModelReplyParse` directly on a successful HTTP
response. The parser reads the reply in one pass, keeps the assistant content
blocks as sent, and decodes tool arguments into typed fields.

`cx-agent-cx.test` holds the part tests and a recorded tape that the runner
replays twice, on the old loop and on vm, and once changed by a byte.
`cx-agent-cx.tools/steps-compare.sh RUN` prints the operations cx-agent and
femtoclaw run to replay each task of a scripted stub run, from a cx built with
`make cx-opcount`.

## License

See [LICENSE](LICENSE). The C originals keep their own MIT licenses, in the
LICENSE files of each `NAME-c` folder.
