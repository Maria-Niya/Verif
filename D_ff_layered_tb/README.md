# Verif

A layered SystemVerilog testbench for a D flip-flop, built as a course assignment (VDS) at PES University, B.Tech ECE.

The aim was to learn how a verification environment is structured (transaction, generator, driver, monitor, scoreboard, environment) by building one for a small design, instead of driving signals from a single flat testbench.

## Design under test

`d_ff`: a D flip-flop with ports `d`, `clk`, `reset`, `q`, `qbar`. The scoreboard's reference behaviour is: on the clock edge, `q = reset ? 0 : d`, and `qbar = ~q`.

## Testbench structure

Files are in `D_ff_layered_tb/`.

| File | What it does |
|---|---|
| `interface.sv` | `intf`: bundles `d`, `reset`, `q`, `qbar`, with `clk` as an input |
| `transaction.sv` | Random `d` and `reset`; `q`/`qbar` hold observed outputs. Constraint makes `reset` high about 5% of the time (`dist {1:=5, 0:=95}`) |
| `generator.sv` | Randomizes `count` transactions and puts them in mailbox 1 |
| `driver.sv` | Gets transactions from mailbox 1 and drives `d` and `reset` on the falling clock edge |
| `monitor.sv` | After each rising edge (+1 time unit), samples `d`, `reset`, `q`, `qbar` and puts them in mailbox 2 |
| `scoreboard.sv` | Gets from mailbox 2, computes expected `q`, prints PASS or an ERROR with expected vs actual values |
| `environment.sv` | Creates the components and mailboxes, sets `num = 20`, runs all four in a `fork...join`, then calls `$finish` |
| `test.sv` | `program` that builds and runs the environment |
| `tbench_top.sv` | Top module: generates the clock (period 10 time units), instantiates the interface, DUT and test, dumps `dump.vcd` |

Flow:

```
generator -> mailbox1 -> driver -> [interface] -> DUT -> [interface] -> monitor -> mailbox2 -> scoreboard
```

## How to run

Tool: [add simulator and version]

```
[add the compile / simulate commands you used]
```

The simulation runs 20 randomized transactions and writes `dump.vcd`.

## Results

The log prints each transaction at the generator, driver, monitor and scoreboard stages. In my run the scoreboard reported `PASS` for the transactions in the log I captured. [Confirm all 20 passed and add a waveform screenshot.]

## Limitations

- Only 20 random transactions, and `reset` is asserted in about 5% of them, so reset behaviour gets little exercise per run
- No functional coverage and no assertions
- Scoreboard prints PASS/ERROR per transaction but does not give a final pass/fail summary
- The scoreboard assumes reset acts at the clock edge; I did not test asynchronous reset behaviour
- Single simple design; this is a learning project, not a reusable verification library

## Author

Niya Maria, B.Tech ECE, PES University, Bengaluru
