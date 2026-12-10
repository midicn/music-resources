# 音乐导航目录

`resources.json` 是人工维护的外站目录。本站分站从 `kb-core/core/sites.yaml` 生成，避免重复维护域名和介绍。

每条外站记录需要唯一 id、官方 HTTPS 地址、分类、原写中英文说明、搜索标签、费用与账号标识、语言及官方核验 sources。费用枚举为 free/open/freemium/paid/mixed，账号为 none/optional/required/varies。featured 控制“常用精选”。核验后更新 checked_on；不承诺外站可商用、不转载图标，不保存精确价格。

外站支持搜索、分类和费用筛选，全部链接在禁用 JavaScript 时仍可直接访问。公开数据副本位于 nav/site/data/resources.json；修改生成文件会在下次构建被覆盖。

运行 `python -m unittest discover -s kb-core/tests -p test_directory.py`、`node --test kb-core/tests/directory.test.cjs`。正式发布须通过完整构建、素材校验与字节装配，并使用现有 Pages 发布流程。
