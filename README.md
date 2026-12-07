# Valley Update Check

This action moved to [`Rein-Security/actions/update`](https://github.com/Rein-Security/actions/tree/main/update). Use it in new workflows:

```yaml
      - id: valley
        uses: Rein-Security/actions/update@v1
```

`Rein-Security/valley-update-action@v1` keeps working. It is an alias that passes every input and output through to `Rein-Security/actions/update@v1`, so existing workflows need no change. Usage, inputs, outputs, examples and the rein-injector chart are documented in the [update action README](https://github.com/Rein-Security/actions/tree/main/update#readme).

See [SECURITY.md](SECURITY.md) to report a vulnerability.
