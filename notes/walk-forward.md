# Walk-Forward Validation

- Split history into rolling windows: fit or select parameters on an earlier window, then test on the next unseen window.
- Walk-forward results are usually worse than in-sample results; that gap is information, not a bug.
- Keep the number of parameter choices small, otherwise walk-forward testing still overfits through selection.
- Record every variant tried, not just the winner, so the selection bias stays visible.
