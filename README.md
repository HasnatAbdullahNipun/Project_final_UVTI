# Physical Design & Synthesis Flow Repository

## Directory Structure

- `synthesis/`: Synthesis scripts & constraints
  - `sdc.tcl`: Synopsys Design Constraints file
  - `synth.tcl`: Main synthesis run script
- `pnr/`: Place and Route flow
  - `scripts/`: Implementation scripts
    - `init.tcl`: Flow initialization
    - `fp.tcl`: Floorplanning script
    - `place.tcl`: Placement script
    - `cts.tcl`: Clock Tree Synthesis script
    - `route.tcl`: Detailed routing script
  - `signedoff/`: Signoff verification folders (`LVS`, `DRC`, `Tempus`, `Voltus`)
