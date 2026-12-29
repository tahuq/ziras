# ziras design notes

These design notes explain why ziras keeps its type summary report sorted, small and free of runtime dependencies.

Goal: type summary for media types. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Type and subtype are case-insensitive, parameter values may not be, so this case is handled explicitly.
