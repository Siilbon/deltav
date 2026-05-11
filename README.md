# DeltaV DCS System Data Extraction

A Python package for extracting and parsing data from Emerson DeltaV distributed control systems. Turns DeltaV flat-file exports and FHX files into pandas DataFrames and NetworkX graphs.

## Usage

### Installation

```bash
pip install git+https://github.com/Siilbon/deltav.git
```

---

### `deltav.modules` — Module list from flat-file exports

Parses the MODT, ANT, and DT flat-files from a DeltaV system download folder (D:/DeltaV/DVData/download) and joins them into a single DataFrame.

```python
from deltav.modules import load_modules

modules = load_modules('MODT.TXT', 'ANT.TXT', 'DT.TXT')
# columns: name, default_display, faceplate, detail, desc,
#          area, area_seq, doid, node_name, node_type
```

---

### `deltav.io` — IO hardware from FHX exports

Parses `.fhx` controller export files for IO card and device assignments.

```python
from deltav.io import read_fhx, parse_trad, parse_devicenet, parse_fhx_directory

# Traditional IO — one row per channel
trad = read_fhx('EXAMPLE_CONTROLLER_IO.fhx', parse_trad)
# columns: controller, subsystem, card_slot, card_definition,
#          position, channel_definition, description, enabled, tag

# DeviceNet — one row per device
dn = read_fhx('EXAMPLE_CONTROLLER_IO.fhx', parse_devicenet)
# columns: device_name, manufacturer, device_type, rev, desc,
#          controller, card, port, address

# Process a whole directory of FHX files
all_trad = parse_fhx_directory('./fhx_exports/', parse_trad)
```

---

### `deltav.em` — Equipment Module SFC logic from FHX exports

Parses Equipment Module `.fhx` files to extract SFC commands, steps, actions, and transitions. Also builds NetworkX graphs of the SFC flow.

```python
from deltav.em import parse_em, parse_em_transitions, parse_em_connections, build_sfc_graph, plot_sfc_graph
from deltav.io import read_fhx

# Actions — one row per action within each step
actions = read_fhx('EXAMPLE_EM.fhx', parse_em)
# columns: em_name, command, step, step_description,
#          action, action_description, action_type, qualifier, expression

# Transitions — one row per transition
transitions = read_fhx('EXAMPLE_EM.fhx', parse_em_transitions)
# columns: em_name, command, transition, termination, expression

# Step↔transition edge list — one row per connection
with open('EXAMPLE_EM.fhx', encoding='utf-16') as f:
    fhx = f.read()

connections = parse_em_connections(fhx)
# columns: em_name, command, from, from_type, to, to_type

# NetworkX graph for a single command
G = build_sfc_graph(fhx, 'COMMAND_00001')
# Step nodes:       node_type='step', description, initial=True on entry step
# Transition nodes: node_type='transition', expression, termination

# Interactive Plotly visualization
fig = plot_sfc_graph(G)
fig.show()
```

---

### `deltav.interlocks` — Interlock, action, and track conditions from FHX exports

Parses `MODULE_INSTANCE` blocks in an FHX file to extract ILK, ACT, and TRK conditions. Each condition is one row.

```python
from deltav.interlocks import parse_interlocks
from deltav.io import read_fhx

df = read_fhx('PLANT_AREA.fhx', parse_interlocks)
# columns: tag, module_class, module_description,
#          type, block_num, cnd_num, description, expression
#
# type values:
#   ILK — interlock condition (trip/shutdown)
#   ACT — action condition (drives output after condition is met)
#   TRK — track condition (tracks a value while condition holds)

# All conditions for a specific tag
df[df['tag'] == 'MODULE_NAME']

# Group by type
df.groupby('type').size()
```

---

### `deltav.utils` — Shared utilities

```python
from deltav.utils import parse_export, rename_extensions

# Parse any DeltaV flat-file export line by line with a named-group regex
df = parse_export('MODT.TXT', pattern=r"MODTI { NAME='(?P<name>[^']*)'...")

# Bulk rename file extensions in a folder (e.g. .SCR → .TXT)
rename_extensions('./download/', current_ext='SCR', new_ext='TXT')
```

## Data sources

| Source | Format | Parser |
|---|---|---|
| DeltaV system download folder | Flat `.TXT` files (MODT, ANT, DT, ...) | `deltav.modules`, `deltav.utils` |
| Controller IO export | `.fhx` (UTF-16) | `deltav.io` |
| Equipment Module export | `.fhx` (UTF-16) | `deltav.em` |
| Control module export | `.fhx` (UTF-16) | `deltav.interlocks` |
