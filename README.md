# bidama-isshou

isshou (一生): a lifetime — what a thing goes through, recorded and read back. Its levels: `raifusaikuru` (ライフサイクル, lifecycles, event-sourced), `nisshi` (日誌, logbook), `anaritikusu` (アナリティクス, analytics)

isshou (一生): a blue bidama: a lifetime — what a thing goes through, recorded and read back. Its levels

## Use

In a project's Bluefile:

```
source("bidama-isshou", "github:pleme-io/bidama-isshou", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("isshou", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/isshou/isshou.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/isshou` with its history.
