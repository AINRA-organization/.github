<picture>
  <source media="(prefers-color-scheme: dark)" srcset="ainra-dark.svg">
  <img src="ainra.svg" alt="The AINRA mark, a globe with one green arc" width="96" height="96">
</picture>

# AINRA, the identity layer for AI agents

An AI agent can carry an AINRA passport. It says who stands behind the agent and what it may do. Anybody can check it on their
own machine, without asking us. When the company behind an agent switches it off, everybody who checks it learns of that.

Today this is a test network on test keys. The real root will be made in a public ceremony that hasn't happened yet.

## Check the work yourself

| What you can look at | Where |
|---|---|
| Check a passport in your browser, then change one byte and watch it be refused | [ainra.org/verify](https://ainra.org/verify.html#try) |
| The code: the core in Rust, with TypeScript and Python packages | [ainra](https://github.com/AINRA-organization/ainra) |
| The Standard, which every registrar and every checker follows | [ainra.org/standard](https://ainra.org/standard.html) |
| Every decision we made, with what we rejected and why | [DECISIONS.md](https://github.com/AINRA-organization/ainra/blob/main/docs/DECISIONS.md) |
| Every security fault we have published, with the versions it touched | [SECURITY.md](https://github.com/AINRA-organization/ainra/blob/main/SECURITY.md) |
| How to check that a release really came from us | [RELEASE-VERIFY.md](https://github.com/AINRA-organization/ainra/blob/main/RELEASE-VERIFY.md) |

Install the checker with `npm i @ainra/sdk` or `pip install ainra`.

## How it is tested

The Rust, TypeScript and Python checkers were written separately. They have to give the same answer, for the same reason, on more
than 1,200 test passports, and most of those are broken on purpose. Releases are signed. You can rebuild the test
passports and samples yourself and compare them byte for byte. For the program itself we can't promise that yet.

## Who builds it

| | | |
|---|---|---|
| <a href="https://github.com/JacobJandon"><img src="https://github.com/JacobJandon.png?size=96" width="48" height="48" alt=""></a> | [JacobJandon](https://github.com/JacobJandon) | Wrote the protocol and looks after the code and the releases |
| <a href="https://github.com/knowunknownn"><img src="https://github.com/knowunknownn.png?size=96" width="48" height="48" alt=""></a> | [knowunknownn](https://github.com/knowunknownn) | Co-founder, strategy and partners |

Nobody outside has confirmed our results yet, and we'd like that to change. If you want to be the first, the
[verifier kit](https://github.com/AINRA-organization/ainra/tree/main/kits/verifier) gives you cases to judge with your own eyes and
code. You can also [run a witness](https://github.com/AINRA-organization/ainra/blob/main/outreach/WITNESS-CALL.md), or write to
info@ainra.org.
