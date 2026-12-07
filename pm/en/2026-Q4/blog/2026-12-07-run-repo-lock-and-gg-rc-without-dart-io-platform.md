<!--
@license
Copyright (c) ggsuite

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Run RepoLock and GgRc without dart:io's platform

## Motivation

- gg runs embedded as well, compiled to WebAssembly. There `pid`,
  `Platform.environment` and random access to files do not exist.
- `RepoLock` and `GgRc` used all three and stopped every command of an
  embedded gg before it started.

## Strategy

- Replace what does not exist by something that works everywhere.
- Read the environment from `GgPlatformDelegate`, which the host fills.
- Keep the behavior of the native gg as it was.

## RepoLock

- `RepoLock.processId`, a random id made once per process, replaces `pid`
  as the owner of a lease.
- A file system that cannot open the lock file for random access, an
  `UnsupportedError`, gets no lock: the command runs without it.

## GgRc

- `GgRc.defaultFile` takes `GG_RC` and the home folder from the environment
  of `GgPlatformDelegate`.

## Open Points

- Without random file access two gg processes on one repo are not kept
  apart.
