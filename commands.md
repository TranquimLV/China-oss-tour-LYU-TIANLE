### Task 1 — Clone과 첫 탐색 / Clone and First Look / 任务一：克隆与初探

```bash
git clone <your-chosen-repo-url>

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS
    $ git clone https://github.com/alibaba/MNN.git
    Cloning into 'MNN'...
    remote: Enumerating objects: 56509, done.
    remote: Counting objects: 100% (114/114), done.
    remote: Compressing objects: 100% (61/61), done.
    remote: Total 56509 (delta 56), reused 54 (delta 53), pack-reused 56395 (from 2)
    Receiving objects: 100% (56509/56509), 319.86 MiB | 11.03 MiB/s, done.
    Resolving deltas: 100% (36094/36094), done.
    Updating files: 100% (8158/8158), done.`
```

```bash
cd <repo-name>

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS
    $ cd MNN/

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)

```

```bash
git log --oneline | wc -l                # 총 커밋 수 / total commits / 总提交数

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ git log --oneline | wc -l
    2902


git log --reverse --oneline | head -5    # 최초 5개 커밋 / earliest 5 / 最早的 5 个

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ git log --reverse --oneline | head -5
    5551108a beta 0.1.0
    07e28c80 beta 0.1.1   - update resources and docs   - unite tensor's width/height/channel/batch getter   - optimize several ops   - fix compile warnings and errors on Ubantu   - some other bug fixes
    195d4395 fix include guard oops
    b5e66c05 Merge pull request #1 from nihui/patch-1
    d427e738 fix image urls in docs, and add height limit for DingDing QRCode.


du -sh .git                              # 저장소 크기 / repo size / 仓库大小

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ du -sh .git
    323M    .git


ls -la                                   # 최상위 구조 / top-level structure / 顶层结构

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ ls -la
    total 356
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 ./
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 ../
    -rw-r--r-- 1 A2627 197609  1528 May 20 20:37 .clang-format
    drwxr-xr-x 1 A2627 197609     0 May 20 20:38 .git/
    -rw-r--r-- 1 A2627 197609   338 May 20 20:37 .git-blame-ignore-revs
    -rw-r--r-- 1 A2627 197609    92 May 20 20:37 .gitattributes
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 .github/
    -rw-r--r-- 1 A2627 197609  7090 May 20 20:37 .gitignore
    -rw-r--r-- 1 A2627 197609  1081 May 20 20:37 .pre-commit-config.yaml
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 .pre-commit-hooks/
    -rw-r--r-- 1 A2627 197609  1063 May 20 20:37 .readthedocs.yaml
    -rw-r--r-- 1 A2627 197609  6091 May 20 20:37 .travis.yml
    -rw-r--r-- 1 A2627 197609   159 May 20 20:37 .trivyignore
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 3rd_party/
    -rw-r--r-- 1 A2627 197609  4893 May 20 20:37 CLAUDE.md
    -rw-r--r-- 1 A2627 197609 44157 May 20 20:37 CMakeLists.txt
    -rw-r--r-- 1 A2627 197609  4195 May 20 20:37 CONTRIBUTING.md
    -rw-r--r-- 1 A2627 197609 11546 May 20 20:37 LICENSE.txt
    -rw-r--r-- 1 A2627 197609 41134 May 20 20:37 MNN.podspec
    -rw-r--r-- 1 A2627 197609  4420 May 20 20:37 MNN_Render.podspec
    -rw-r--r-- 1 A2627 197609 13341 May 20 20:37 README.md
    -rw-r--r-- 1 A2627 197609 10211 May 20 20:37 README_CN.md
    -rw-r--r-- 1 A2627 197609 13135 May 20 20:37 README_JP.md
    -rw-r--r-- 1 A2627 197609 10474 May 20 20:37 README_TW.md
    -rw-r--r-- 1 A2627 197609  1160 May 20 20:37 SECURITY.md
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 apps/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 backupcode/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 benchmark/
    -rwxr-xr-x 1 A2627 197609 27869 May 20 20:37 build_lib.sh*
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 ciscripts/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 cmake/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 codegen/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 demo/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 doc/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 docs/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 express/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 include/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 package_scripts/
    -rwxr-xr-x 1 A2627 197609  4788 May 20 20:37 prepare_qnn_deps.sh*
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 project/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 pymnn/
    -rw-r--r-- 1 A2627 197609  1180 May 20 20:37 release.sh
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 resource/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 schema/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 skills/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 source/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 test/
    -rw-r--r-- 1 A2627 197609   196 May 20 20:37 test.bat
    -rw-r--r-- 1 A2627 197609  9231 May 20 20:37 test.ps1
    -rw-r--r-- 1 A2627 197609 28542 May 20 20:37 test.sh
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 tools/
    drwxr-xr-x 1 A2627 197609     0 May 20 20:37 transformers/
```
`

### Task 2 — 커뮤니티와 마주하기 / Meet the Community / 任务二：认识社区

```bash
git shortlog -sn | head -15                          # TOP 15 기여자 / top 15 contributors / 前 15 名贡献者

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ git shortlog -sn | head -15
    659  xiaying
    424  jxt1234
    292  MNNSyncBot
    212  游薪渝(揽清)
    192  若遗
    146  王召德
    62  liqing
    44  tianbu.xsw
    38  弗人
    32  Jules
    32  li-qing
    31  zhaode.wzd
    30  誉阳
    23  ihb2032
    23  yanxing

git log --since="6 months ago" --oneline | wc -l     # 최근 활동 / recent activity / 近期活动

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ git log --since="6 months ago" --oneline | wc -l
    486

```

### Task 3 — 한 커밋의 이야기 읽기 / Read the Story of One Commit / 任务三：读懂一次提交的故事

```bash
git log --grep="fix" --oneline | head -10    # 키워드 검색 / search by keyword / 关键词搜索

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ git log --grep="fix" --oneline | head -10
    d313169a [LLM:Bugfix] fix dflash windows msvc compile error.
    64f4aee6 [MNN:Bugfix] fix QNN windows msvc compile error.
    37d4360c [MNNConvert:Bugfix] Fix ONNX Resize optional inputs and Einsum lowering (#4254)
    a35f1526 [Metal: Bugfix] add metal api compatible protection
    7fc6bccf [LLM:Bugfix] Reset linear-attention states in `llm_demo` (#4424)
    5a4c70b4 [LLM:Bugfix] fix vision encoder memory leaks and latency growth (#4441)
    20e0c67c [Diffusion:Bugfix] Fix llm link in sep-build mode (#4438)
    9d76f8a7 [LLM:Bugfix] fix Gemma3 dual-RoPE export and Qwen3-VL bilinear sampling
    35ba41e9 [MNN:Bugfix] fix MNN2QNNModel compile error in Windows.
    c04ad601 [LLM:Bugfix] fix cache mismatch and mrope support in speculative decoding. (#4421, #4410)

git show <commit-hash>                       # 전체 변경 내용 / full diff / 完整变更

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ git show 9d76f8a7
    commit 9d76f8a706b2b0ec7e32a3bf6ca35c0c26a38443
    Author: MNNSyncBot <hi@zhaode.wang>
    Date:   Sat May 9 11:35:06 2026 +0800

        [LLM:Bugfix] fix Gemma3 dual-RoPE export and Qwen3-VL bilinear sampling

        Discussed-in: Merge-Request 27279138 , URL: https://code.alibaba-inc.com/AliNN/AliNNPrivate/codereview/27279138
        GitOrigin-RevId: 60737fb08e33175ba67801a12ff3cadc3a118752

    diff --git a/transformers/llm/engine/src/omni.cpp b/transformers/llm/engine/src/omni.cpp
    index 5b98f1ff..bc64f73b 100644
    --- a/transformers/llm/engine/src/omni.cpp
    +++ b/transformers/llm/engine/src/omni.cpp
    @@ -438,7 +438,7 @@ std::vector<int> Omni::qwen2VisionProcess(VARP image) {
                    idx_ptr[0 * num_patches + idx] = h_idx_floor * num_grid + w_idx_floor;
                    idx_ptr[1 * num_patches + idx] = h_idx_floor * num_grid + w_idx_ceil;
                    idx_ptr[2 * num_patches + idx] = h_idx_ceil * num_grid + w_idx_floor;
    -                idx_ptr[3 * num_patches + idx] = h_idx_ceil * num_grid + w_idx_:

git show <commit-hash> --stat                # 변경된 파일 / files changed / 变更文件

    A2627@LAPTOP-A609T7RI MINGW64 /e/project/LYU_TIANLE/DCU/OSS/MNN (master)
    $ git show 9d76f8a7 --stat
    commit 9d76f8a706b2b0ec7e32a3bf6ca35c0c26a38443
    Author: MNNSyncBot <hi@zhaode.wang>
    Date:   Sat May 9 11:35:06 2026 +0800

        [LLM:Bugfix] fix Gemma3 dual-RoPE export and Qwen3-VL bilinear sampling

        Discussed-in: Merge-Request 27279138 , URL: https://code.alibaba-inc.com/AliNN/AliNNPrivate/codereview/27279138
        GitOrigin-RevId: 60737fb08e33175ba67801a12ff3cadc3a118752

    transformers/llm/engine/src/omni.cpp          |  4 ++--
    transformers/llm/export/utils/model.py        | 14 ++++++++++----
    transformers/llm/export/utils/model_mapper.py |  5 +++++
    3 files changed, 17 insertions(+), 6 deletions(-)
```
