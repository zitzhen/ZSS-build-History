# zhento-Software-Source build logs

Build logs of every publish run of
[zhento-Software-Source](https://github.com/zitzhen/zhento-Software-Source), the apt repository
published at <https://apt.zhento.zitzhen.cn>.

Each directory is one publish run, named `<date>-<run-id>` in UTC, and
contains one `<owner>-<repo>.log` per package built in that run. Nothing
is deleted, so older runs stay available.

The `.deb` packages built by a run are attached to that run's release,
not committed here: the git history holds text only, and a package can
still be downloaded from the release without cloning.

The same logs are also served over HTTPS under the apt repository at
<https://apt.zhento.zitzhen.cn/log/>.

## Run index

| Run | Date (UTC) | Packages | Release |
| --- | --- | ---: | --- |
| [`2026-12-31-53020787144/`](https://github.com/zitzhen/ZSS-build-History/tree/main/2026-12-31-53020787144) | 2026-12-31 | 4 | [release](https://github.com/zitzhen/ZSS-build-History/releases/tag/2026-12-31-53020787144) |
| [`2026-12-16-49810167399/`](https://github.com/zitzhen/ZSS-build-History/tree/main/2026-12-16-49810167399) | 2026-12-16 | 1 | [release](https://github.com/zitzhen/ZSS-build-History/releases/tag/2026-12-16-49810167399) |
| [`2026-12-05-47472737539/`](https://github.com/zitzhen/ZSS-build-History/tree/main/2026-12-05-47472737539) | 2026-12-05 | 2 | [release](https://github.com/zitzhen/ZSS-build-History/releases/tag/2026-12-05-47472737539) |
| [`2026-12-03-47122795001/`](https://github.com/zitzhen/ZSS-build-History/tree/main/2026-12-03-47122795001) | 2026-12-03 | 2 | [release](https://github.com/zitzhen/ZSS-build-History/releases/tag/2026-12-03-47122795001) |
| [`2026-12-02-46903639667/`](https://github.com/zitzhen/ZSS-build-History/tree/main/2026-12-02-46903639667) | 2026-12-02 | 2 | [release](https://github.com/zitzhen/ZSS-build-History/releases/tag/2026-12-02-46903639667) |

Each release named after a run carries that run's log files and the
`.deb` packages it built as release assets, so a run can be downloaded
without cloning.
