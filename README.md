# Citygame iOS — native compile fixture

This public repository contains the sanitized source needed to compile Frost Rally's native iOS executable. The downloadable artifact is a toolchain/compile fixture, not the full game. User-supplied vehicle models, private asset catalogs and private runtime data are deliberately excluded. No signing secrets are included. A valid Apple signing and provisioning process is required before installation.

The GitHub Actions workflow builds native iPhone and simulator targets with Apple's SDK. Source archive chunks are verified before extracting.