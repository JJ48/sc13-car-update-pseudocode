# SimCity (2013) Car Update: Pseudocode and Listings

Reverse engineering notes on the car update of SimCity (2013), EA App build 10.3.6.0 (changelist 997255):

- `docs/re/PSEUDO_CAR_STEP.md`: line-by-line pseudocode with addresses.
- `docs/re/GATE_*`: annotated listings used to verify the places the mod hooks.

These files are the companion of [sc13-traffic-helper](https://github.com/JJ48/sc13-traffic-helper), which holds the mod. They are kept in a repository of their own. The notes refer to other working notes by name (for example `Q22` or `phase0_notes`); those are not published.

This project is not affiliated with or endorsed by Electronic Arts or Maxis. The notes were written for interoperability and research, to repair a defect in how the game updates its cars. They contain no game binaries or assets.

## License

Licensed under either of the following, at your option:

- [Apache License, Version 2.0](LICENSE-APACHE) ([license text](https://www.apache.org/licenses/LICENSE-2.0))
- [MIT License](LICENSE-MIT) ([license text](https://opensource.org/licenses/MIT))
