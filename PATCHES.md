# What this fork adds

A copy of [xenosworks/xsdk](https://github.com/xenosworks/xsdk) with corrections that are not in its main branch yet, for
all projects of eggi36 that use xsdk. Nothing is developed here: changes belong into the original.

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

35 is merged at `dbb1a05`. It contains 30, and also 9, 11, 16, 24, 25 and 26, on which they are based.

Not tried by the authors of 35: leaving through "Xbox Home" in the guide, and interlaced outputs with it.

| Tag | Tried on a console |
|---|---|
| `stable-1` | 2027-01-01, with the menu of DashCompat 80, which only uses the files for the display (RGH, kernel 17559): 1080p over HDMI, and no HDMI. The guide shows, and the next program starts. Not tried: 720p and where notifications show |

## Use it in a project

```
git clone --branch stable-1 https://github.com/eggi36/xsdk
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
