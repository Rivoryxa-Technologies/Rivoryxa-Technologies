# Rivoryxa Technologies

RTL verification for semiconductor and RISC-V teams. We investigate design bugs, coverage gaps, and design rules, with evidence your team can inspect and rerun.

We agree the question, inputs, deliverables, and completion criteria before work starts. When a check cannot establish an answer, we record the remaining uncertainty and the next step.

## Selected results

Bugs we found, reproduced and fixed in the projects themselves, reviewed and merged by their maintainers, plus investigations we published.

| Organisation | Work | Result |
| --- | --- | --- |
| **Microsoft** | CHERIoT Ibex core: wrong limit in a range check | [Merged](https://github.com/microsoft/cheriot-ibex/pull/106) by a Microsoft engineer |
| **CEA, France** | CV32E40P: do two FPU fixes hold when pipelined? | Yes, in every run: [public report](https://github.com/Rivoryxa-Technologies/core-v-investigation-reports/blob/main/cv32e40p-trl5/02-issue-1060-pipelined-fpu.md) |
| **ETH Zurich and Bologna** | PULP AXI bus library: width converter | 2 write-response bugs found with formal checks |
| **UC Berkeley** | Saturn vector unit: wrong float rounding | [Merged](https://github.com/ucb-bar/saturn-vectors/pull/117) |
| **CHIPS Alliance** | VeeR EL2 core: trap reported the wrong instruction | [Merged](https://github.com/chipsalliance/Cores-VeeR-EL2/pull/651) |
| **CHIPS Alliance** | Caliptra subsystem: Let FcAxiFilterDiscard_A wait for the write data | [Approved](https://github.com/chipsalliance/caliptra-ss/pull/1534) |
| **OpenHW Foundation** | CV32E40P core: 15 coverage holes, open two years | All 15 answered: [report](https://github.com/Rivoryxa-Technologies/core-v-investigation-reports/blob/main/cv32e40p-trl5/03-coverage-holes-trl5-scope.md); 3 pull requests merged ([#1072](https://github.com/openhwfoundation/cv32e40p/pull/1072), [CVE2 #334](https://github.com/openhwgroup/cve2/pull/334), [core-v-mcu #371](https://github.com/openhwgroup/core-v-mcu/pull/371)) |
| **Verilator** | Simulator: some assertions could never fail | [Merged](https://github.com/verilator/verilator/pull/9382) |

Every merged pull request, kept up to date by GitHub: [live list](https://github.com/search?q=author%3Aavinashkollu-git+is%3Apr+is%3Amerged&type=pullrequests).

## How we work, in sixteen documents

[CORE-V investigation reports](https://github.com/Rivoryxa-Technologies/core-v-investigation-reports) shows the method applied to real OpenHW CORE-V issues: sixteen public GitHub issues taken to a disposition, each with the evidence, the proof scope, and the limits written down.

Every report follows the clause order used in published silicon errata and anomaly reports: status, description, conditions, implications, action, evidence, limitations and scope, provenance. Where a field was not recorded, it says so rather than being filled in. Ten of the sixteen issues were still open upstream when the reports were published, and none of the reports has been submitted upstream.

Read [issue 1010](https://github.com/Rivoryxa-Technologies/core-v-investigation-reports/blob/main/reports/rtl-triage-cv32e40p-1010.pdf) first. It is three pages: a coverage hole proven unreachable, the two proofs that establish it, the cover that shows the proofs are not trivially true, the waiver text, and what the result does not establish.

## Integration and subsystem examples

These are public educational demonstrations, not client results or production IP. Each repository states its environment and limitations. A deliberately introduced bug is labelled as such.

| Problem to explore | Repository | Evidence to inspect |
| --- | --- | --- |
| A timer write crosses the interrupt threshold at rollover | [Historical upstream timer regression](https://github.com/Rivoryxa-Technologies/riscv-act4-verification/tree/main/historical) | Two ordinary cases pass before and after; five boundary cases fail before the upstream fix and pass after, including a spurious interrupt. Independent reproduction, not our discovery |
| Architectural tests must match the core configuration | [RISC-V ACT4 integration](https://github.com/Rivoryxa-Technologies/riscv-act4-verification) | Fresh generation and 94 named RTL test results for pinned CV32E40P v2 RV32IMC; not general certification |
| FIFO pointers or synchronizer staging change incorrectly | [Bound FIFO assertions](https://github.com/Rivoryxa-Technologies/fifo-assertion-verification) | Concurrent traffic at depths 4/8 and widths 5/8/13; independent flag checks and a stale full-comparator defect; 28 expected outcomes |
| Debug halt and a qualified interrupt arrive together | [RISC-V debug and interrupts](https://github.com/Rivoryxa-Technologies/riscv-debug-interrupt-verification) | Real pinned CV32E40P controller; synthetic temporal faults pass the ordinary regression but fail checks around stalls, exception flush, and debug return |
| A regression reports success with incomplete evidence | [Verification automation](https://github.com/Rivoryxa-Technologies/verification-automation) | Complete result matrices from three pinned RTL projects, source hashes, failure handling, and CI |

Start with the README in a repository. It explains the problem, reproduction command, recorded results, and limits. The repositories include automated runs, measured tool times, and contribution instructions. Tool runtimes are not client delivery estimates. Scenario counts are not code coverage or proof of all behaviour.

## Smaller examples of the method

These compact teaching designs explain individual checks and testbench tools. They are not evidence of complex IP verification.

| Problem to explore | Repository | Evidence to inspect |
| --- | --- | --- |
| A receiver pauses while data is waiting | [Ready/valid buffer](https://github.com/Rivoryxa-Technologies/ready-valid-verification) | Data stability, ordered transfers, backpressure, and a detected seeded defect |
| Reset arrives while requests are still pending | [Reset recovery](https://github.com/Rivoryxa-Technologies/reset-recovery-verification) | Flush contract, recovery, and detection of a stale response |
| One requester keeps losing access to a shared resource | [Round robin arbitration](https://github.com/Rivoryxa-Technologies/round-robin-verification) | Grant safety and bounded waiting in accepted grants, tested against a fixed priority mutant |
| A controller must keep two directions mutually exclusive | [Formal FSM](https://github.com/Rivoryxa-Technologies/formal-fsm-verification) | Safety proof and reachability checks under the documented model |
| UVM classes need to run and detect a wrong result | [Executed UVM ALU](https://github.com/Rivoryxa-Technologies/uvm-execution-verification) | Three seeds with 200 scoreboard matches each, plus a detected injected mismatch; no class-covergroup coverage claim |
| A testbench needs to predict the correct answer | [Python ALU testbench](https://github.com/Rivoryxa-Technologies/cocotb-alu-verification) | Reference model, directed and random tests, and operation counts |
| A timer interrupt disappears after its compare value | [RISC-V machine timer](https://github.com/Rivoryxa-Technologies/riscv-mtimer-verification) | Seeded failure, simulation, formal counterexample, checked correction, and coverage dispositions |
| A random test misses corruption when a FIFO fills | [Asynchronous FIFO](https://github.com/Rivoryxa-Technologies/cdc-verification) | Directed failure on a seeded variant and passing functional tests at three clock pairs |

## Services supported by these examples

- **RISC-V verification:** investigate a defined architectural or subsystem requirement, with the tested configuration and limits recorded.
- **RISC-V architectural tests (ACT4):** pinned test generation, simulator integration, and a complete result matrix for the agreed core configuration.
- **Debug, interrupt, and exception verification:** directed checks of agreed control interactions. The public controller example does not establish whole-core debug compliance or CSR masking behaviour.
- **Verification automation:** reproducible regression execution and validation of complete, current evidence.
- **Bug reproduction and root cause:** a replayable failure when one can be found, a cause analysis, and checks of a proposed correction.
- **Coverage closure:** investigate gaps and record directed tests, proofs, supported waivers, or unresolved outcomes.
- **Formal verification and SVA:** design properties, assumptions, counterexamples, proof scope, and reachability checks.
- **Simulation environments:** cocotb or UVM stimulus, reference models, automatic checking, and supported coverage or scenario reports for an agreed scope.
- **Asynchronous FIFO verification:** functional checks for loss, duplication, and reordering across the tested clocks and reset conditions, plus bound pointer and synchronizer assertions where agreed. This does not replace structural CDC analysis or electrical sign off.

## Reference code with limited evidence

The [SVA library](https://github.com/Rivoryxa-Technologies/riscv-sva-library) remains a code reference with lint results, not a completed formal proof. The [original UVM ALU source](https://github.com/Rivoryxa-Technologies/uvm-alu-testbench) now links to the separate pinned execution runner above, which documents its simulator compatibility and coverage limitations.

## Reproduce or contribute

Open an issue with the repository revision, tool versions, command, expected behaviour, and actual log. For a proposed correction, include a test that fails before the change and passes after it. Do not upload proprietary RTL or client information to these public repositories.

Confidential work begins with an agreed scope, NDA, and source exchange process.

[Website](https://www.rivoryxatechnologies.com/) · [Discuss a verification problem by email](mailto:rivoryxatechnologies@gmail.com) · [LinkedIn](https://www.linkedin.com/company/rivoryxa-technologies/)
