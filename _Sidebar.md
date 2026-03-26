**TWS Headless**

- [Home](Home)

---

**[Theory of Operation](Theory-of-Operation)**
- Startup sequence
- Market data & streams
- Plugin execution
- Holdings & bookkeeping
- Order lifecycle
- State persistence

---

**[CLI — Task Guide](CLI)**
- [See what's going on](CLI#how-do-i-see-whats-going-on)
- [Fund a plugin](CLI#how-do-i-fund-a-plugin)
- [Transfer assets](CLI#how-do-i-transfer-assets-between-plugins)
- [Load and start a plugin](CLI#how-do-i-load-and-start-a-plugin)
- [Stop or pause a plugin](CLI#how-do-i-stop-or-pause-a-plugin)
- [Place a manual trade](CLI#how-do-i-place-a-manual-trade)
- [Send a plugin request](CLI#how-do-i-send-a-custom-request-to-a-plugin)
- [Manage instrument list](CLI#how-do-i-manage-a-plugins-instrument-list)
- [Reconcile holdings](CLI#how-do-i-reconcile-plugin-holdings-with-ib)
- [Move paper → live](CLI#how-do-i-move-a-plugin-from-paper-to-live)
- [Shut down](CLI#how-do-i-shut-down-gracefully)
- [Full command reference](CLI#full-command-reference)

---

**[Plugin Manual](Plugin-Manual)** ← complete reference
- [Instance Registry](Plugin-Manual#71-plugin-instance-registry)
- [Export / Import](Plugin-Manual#72-export--import--portable-instances)

**[Bar Store](Bar-Store)**
- [Concepts](Bar-Store#concepts)
- [API reference](Bar-Store#api-reference)
- [CLI — historical fetch/coverage/purge](Bar-Store#cli--ibctlpy-historical)
- [Using BarStore in a plugin](Bar-Store#using-barstore-in-a-plugin)
- [Paper test](Bar-Store#paper-test)

**[Plugin Design](Plugin-Design)**
- File layout
- Lifecycle methods
- State persistence
- Market data streams
- Trade signals
- Order callbacks
- Holdings management
- MessageBus
- ContractBuilder
- Instrument compliance
- Multiple instances (slots)
- CLI help & messaging
- Threading rules
- Full example
