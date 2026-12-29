# Ideas

This directory is the permanent archive of every product idea that was written
up as a product requirements document (PRD) and decided on, including those that
were ultimately rejected.

Browse the [index](./INDEX.md) for accepted, rejected, and superseded PRDs. Raw
ideas that have not been written up are in the
[discussions](https://github.com/kieranpotts/ideas/discussions).

## Layout

Each PRD is a directory:

```
ideas/
├── INDEX.md          # The catalog of every PRD, with its number.
├── TEMPLATE.md       # The starting point for a new PRD.
└── <slug>/           # Root directory for one PRD.
    ├── README.md     # The PRD itself.
    └── …             # Research, sketches, or other supporting artifacts.
```

A PRD's directory holds its `README.md` – copied from
[`TEMPLATE.md`](./TEMPLATE.md) – plus any supporting artifacts.

Merged PRDs are preserved as they were agreed. The
[contributing guide](../CONTRIBUTING.md#rules) lists the fields you can update
after merging. Specifications link to these documents, so do not rename or
remove their directories.

See the [contributing guidelines](../CONTRIBUTING.md) for details of the process
to create new PRDs, and the [agent skills](../.agents/skills/) that can be used
to automate this process.
