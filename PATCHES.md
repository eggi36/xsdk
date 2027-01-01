# What this fork adds

A copy of [xenosworks/xsdk](https://github.com/xenosworks/xsdk) with corrections that are not in its main branch yet, for
all projects of eggi36 that use xsdk. Own changes are rare and listed below: they belong into the original.

| Branch or tag | Contents |
|---|---|
| `main` | the original, without a change |
| `stable` | `main` and the pull requests below |
| `stable-1`, `stable-2`, ... | a state of `stable` that worked on a real console. These never change |

## Pull requests in `stable`

| Number | What it corrects | Since |
|---|---|---|
| [30](https://github.com/xenosworks/xsdk/pull/30) | The guide did not show with 480i, 576i and 1080i. A console without a picture over HDMI has 480i or 576i. Also the letterbox on narrow screens, and a hang when a display comes on after the program | `stable-1` |
| [35](https://github.com/xenosworks/xsdk/pull/35) | Notifications of the system were in the wrong place, and squashed, over pictures as large as the output. Adds `xsdk_display_set_mode` and `xsdk_present_reset` | `stable-1` |
| [12](https://github.com/xenosworks/xsdk/pull/12) | No socket worked (error 10013), because the `.xex` did not ask for the right to use ordinary connections. `tools/elf2xex.py` does that now. A project with a packer of its own has to set 0x40 in the system flags (header 0x30000) itself | `stable-2` |
| [15](https://github.com/xenosworks/xsdk/pull/15) | The console could hang when one thread closed a socket that another one was using. File and socket slots were used again too early. Arguments that XAM does not accept are refused before. Contains 5 | `stable-2` |
| [21](https://github.com/xenosworks/xsdk/pull/21) | The console could hang when another thread than the drawing one ended the program. Contains 14 | `stable-2` |
| [27](https://github.com/xenosworks/xsdk/pull/27) | Data of a thread was freed before the destructors of `thread_local` objects used it. Newer than 10, which is the same | `stable-2` |

## Own changes

These should go into the original, too.

| What it corrects | Since |
|---|---|
| A genuine devkit stopped as it loaded a title, with a black picture and a dump: its debug kernel refuses the atomics of GCC (`lwarx`, `stwcx.`). `tools/elf2xex.py` no longer marks the code so that the kernel looks through it. The atomics are the same as on other consoles. A project with a packer of its own has to leave out 0x20 in the flags of the PE section itself | `stable-3` |

35 is merged at `dbb1a05`. It contains 30, and also 9, 11, 16, 24, 25 and 26, on which they are based.

Not tried by the authors of 35: leaving through "Xbox Home" in the guide, and interlaced outputs with it.

| Tag | Tried on a console |
|---|---|
| `stable-1` | 2027-01-01, with the menu of DashCompat 80, which only uses the files for the display (RGH, kernel 17559): 1080p over HDMI, and no HDMI. The guide shows, and the next program starts. Not tried: 720p and where notifications show |
| `stable-2` | 2027-01-01, `xsdk_test` and `splash_check` (RGH, kernel 17559, 1080p over HDMI): 720 of 720 and 12 of 12 checks passed, among them those for the network, threads and files. `notify_check` with a 720p output: 18 of 18, notifications show where they belong. The menu of DashCompat was only tried in an emulator with it. Not tried: closing a socket that another thread uses, and a program that another thread than the drawing one ends |
| `stable-3` | 2027-01-01, `splash_check` on a genuine devkit (Slim Test Kit, debug kernel 17489, 1280x720 scaled to 1080p): 12 of 12 checks passed, with 82 such instructions in the program. Not tried again on an RGH console: the difference to `stable-2` is one flag in the header of each section |

## Known limits

Found while reading 15 and 21, in `stable-2` and `stable-3`, and not corrected here:

- End the splash (`xsdk_splash_end`) before `xsdk_gpu_close`. Otherwise its thread goes on, and the program can hang at its end.
  `_exit` and `xsdk_present_close` do that themselves.
- `recv` with `MSG_PEEK` keeps what the first call got, 256 bytes at most, and does not ask for more. Do not wait in a loop until
  a peek returns enough. `recvfrom` does not support `MSG_PEEK`, and does not know what an earlier peek of `recv` has read.
- `close` of a socket waits until other threads have left their calls with it. Calling `shutdown` before should end these; not tried.
- A thread that draws in the destructor of a `thread_local` object counts as the drawing one after its end.

## Use it in a project

```
git clone --branch stable-3 https://github.com/eggi36/xsdk
```

- Name the tag in the documentation of the project, not `stable`, so that a build gives the same result later.
- xsdk becomes part of every `.xex`. A correction only gets into a program when it is built again.
- The compiler is the one of `main`. Whoever has built it for 6fc9217 does not have to do that again.
- A project that only compiles some files of xsdk for the display, and not its library, also needs `src/terminate.c`, the
  function `xsdk_splash_settle` (from `src/splash.c`, or an empty one without a splash), and these functions of
  `xboxkrnl.exe`: `0x015`, `0x1BA`, `0x1C4`, `0x1C5`, `0x1D3`, `0x2D2`, and `0x1D4` if it links without `--gc-sections`.

## Update it

1. `main`: "Sync fork" on GitHub.
2. Merge `main` into `stable`. Remove a line from the table above when the original contains the pull request.
3. Build the projects with it, try one on a console, and only then make the next tag.
