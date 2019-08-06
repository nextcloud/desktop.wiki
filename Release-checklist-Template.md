## 📅 Plan
- [ ] RC1: 26.08.19
- [ ] Final Release: after two weeks time (max) of latest RC release.

## 🔮 Milestone
- [2.5.4 🐛 Bug fixes](https://github.com/nextcloud/desktop/milestone/8)

### 🔙 Backports:
- [label:backport-request](https://github.com/nextcloud/desktop/issues?q=is%3Aopen+is%3Apr+label%3Abackport-request)

### 👥 Open PR's:
- [milestone:"2.5.4 🐛 Bug fixes"](https://github.com/nextcloud/desktop/issues?q=is%3Aopen+is%3Apr+milestone%3A%222.5.4+%F0%9F%90%9B+Bug+fixes%22)

## 🍴 Create stable-x.y branch & use it for release
- [ ] Create branch ```stable-2.5.5```
- [ ] Backport master merged PR's when needed using the backport bot by commenting:
```
/backport to stable-2.5.5
```
- [ ] Bump version in master in [VERSION.cmake](https://github.com/nextcloud/desktop/blob/master/VERSION.cmake)

## 📝 Changelog
- [ ] Get changelog using [github_helper scripts](https://github.com/nextcloud/github_helper/tree/master/changelog)
- [ ] Update ```CHANGELOG.md``` with the new changelog.

## 🏭 Tag and build
- [ ] Create tag
```
$ git tag -s v2.5.3-rc1 -m "Release..."
$ git checkout -b stable-2.5.3-rc1
$ git push origin --tags
```
- [ ] Create pre-release/release at [nextcloud/desktop/releases](https://github.com/nextcloud/desktop/releases) with the new changelog.
- [ ] Login on the build servers to change the scripts with the current tag and version suffix and to build the release:
    - [ ] via Parallels for the Mac OS
    - [ ] via RDP for Windows
    - [ ] via ssh for Linux      
- [ ] Move new pkg/exe/AppImage it to (desktop/releases/)[https://download.nextcloud.com/desktop/releases/]
- [ ] 🔔 Notify Marketing to share the release in the proper channels.