# sandbox

CI sandbox for running full Rust test suites (with libclang/llvm available)
against audit targets that can't build in the main agent exec environment.

Trigger manually via Actions tab -> rust-audit-ci -> Run workflow, passing:
- target_repo: git URL of the repo under audit
- target_ref: branch/tag/sha
- test_cmd: test command (default `cargo test --all-features --workspace`)
