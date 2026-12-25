# Changelog

## [3.0.0](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v2.0.0...v3.0.0) (2026-12-25)


### ⚠ BREAKING CHANGES

* **generator:** GET /download, GET /build/data and GET /generator/generate are removed. Stelaris must switch to the editor release flow (GET /projects/{projectId}/local-build and POST /generator/release).

### Features

* **pack:** build the resource pack from the project's assets ([#242](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/242)) ([1fa12a5](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/1fa12a59aa20d7c7d86d5ce74e9da2a486695bd1))


### Bug Fixes

* **chart:** pass route timeouts through to the httproute ([#230](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/230)) ([34f46f9](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/34f46f9a30578db32902874bec7efc328d25535c))
* **deps:** update awssdk to v2.44.10 ([#246](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/246)) ([3120580](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/3120580831d91c3375f7ed67f194c09a82aca31b))
* **deps:** update awssdk to v2.44.11 ([#247](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/247)) ([16c3032](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/16c3032e92e2318d2cae4801f6a12c52b1eebb50))
* **deps:** update awssdk to v2.44.12 ([#248](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/248)) ([1e7daf7](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/1e7daf716c1488652d031b6f6981a334164061d0))
* **deps:** update awssdk to v2.44.13 ([#249](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/249)) ([a50c609](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/a50c609966d76f7f87fa2efdd84732942e1eb47b))
* **deps:** update awssdk to v2.44.14 ([#250](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/250)) ([347032c](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/347032cb954b1199fa62296bfcd8e915e9c90586))
* **deps:** update awssdk to v2.44.8 ([#244](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/244)) ([469008c](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/469008cc79d964266c6545d28d274531f44ed743))
* **deps:** update awssdk to v2.44.9 ([#245](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/245)) ([7a78965](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/7a78965a72bbffbcf213abf89d60ed73e7c25361))
* **deps:** update awssdk to v2.45.0 ([#251](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/251)) ([07871f3](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/07871f39bc74d53e721aa111f8acab7b4b94ebe8))
* **deps:** update awssdk to v2.45.1 ([#253](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/253)) ([81ff338](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/81ff338e0886aa3b41298e283cd22502ff895b31))
* **deps:** update awssdk to v2.46.0 ([#254](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/254)) ([0c19431](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/0c1943155928b20ee8044f2740ab4f86f665407a))
* **deps:** update awssdk to v2.46.1 ([#255](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/255)) ([40cb8fe](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/40cb8fe3f62992e4fbd2aa6af065e3f50042fe17))
* **deps:** update awssdk to v2.46.10 ([#270](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/270)) ([0a43c27](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/0a43c27ba5581583c36d09dcfb98dff805301a18))
* **deps:** update awssdk to v2.46.11 ([#272](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/272)) ([0f0e8b0](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/0f0e8b0c0c84dfa6253e4cbefcfe7f7998958d8f))
* **deps:** update awssdk to v2.46.12 ([#273](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/273)) ([0607b3c](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/0607b3ca5a638c4bf9a5cea3eab80811df6c24c7))
* **deps:** update awssdk to v2.46.13 ([#274](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/274)) ([4f32f9b](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/4f32f9bab55761f4fed5886c9be28d28e0d59371))
* **deps:** update awssdk to v2.46.14 ([#275](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/275)) ([073914f](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/073914f5d95529d8e76474386d1371afb74b4d38))
* **deps:** update awssdk to v2.46.15 ([#276](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/276)) ([ca7bc0d](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/ca7bc0dd5fec496694b33188f492e197324ee7c2))
* **deps:** update awssdk to v2.46.16 ([#277](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/277)) ([6e360f3](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/6e360f32d821e61e94fa30e604a1615bc775cdd1))
* **deps:** update awssdk to v2.46.17 ([#284](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/284)) ([7426506](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/7426506faee1b1c90ff490bd8a72dda2bfb73767))
* **deps:** update awssdk to v2.46.18 ([#286](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/286)) ([fd8256b](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/fd8256b89f82611ee44cba80fff65e3949b47ab3))
* **deps:** update awssdk to v2.46.2 ([#256](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/256)) ([8d9ffd3](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/8d9ffd379acda80f6728ad957ee7b0c0a7f4f59f))
* **deps:** update awssdk to v2.46.3 ([#258](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/258)) ([513010b](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/513010b7f01c23571e9bd04ea9a8d904c9b3afe4))
* **deps:** update awssdk to v2.46.4 ([#259](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/259)) ([12660bb](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/12660bb9063c62e24cdcae84a9e4bed90892e125))
* **deps:** update awssdk to v2.46.5 ([#260](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/260)) ([df3dd0f](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/df3dd0fc20c176b7a2638a976a9a64949495c8db))
* **deps:** update awssdk to v2.46.6 ([#261](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/261)) ([6e84bb6](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/6e84bb6dc408419ef50d1a6de510c955118505ce))
* **deps:** update awssdk to v2.46.7 ([#262](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/262)) ([e25f385](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/e25f3853ba2ef0728151d5ddd46da5bebff54ab1))
* **deps:** update awssdk to v2.46.8 ([#266](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/266)) ([c7e36a2](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/c7e36a25350b3a0a0e8b29566d808aef46f5e6ff))
* **deps:** update awssdk to v2.46.9 ([#267](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/267)) ([2255344](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/225534451db7075fc102ec82ff12913addbf86e9))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.10.0 ([#287](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/287)) ([bb9c1ae](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/bb9c1aefde95193f944c129aee0213b7e04b4022))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.10 ([#278](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/278)) ([cff5953](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/cff5953974141a51d417144242441daf04c4b9a4))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.11 ([#279](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/279)) ([87c0924](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/87c092489f4cd6e809591257b4a14aa0d0fe1816))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.9.0 ([#282](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/282)) ([addf409](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/addf409bb625ea842581bf9a8c5785a2d337b7d1))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.9.1 ([#285](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/285)) ([f942d8b](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/f942d8b12072b94e99f038a96c1c5d4d994bf02e))
* **deps:** update dependency net.onelitefeather.vulpes:vulpes-codegen to v0.4.0 ([#227](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/227)) ([4413b68](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/4413b6852bef288d9436cee433108ca88e792eac))
* **deps:** update dependency net.onelitefeather.vulpes:vulpes-codegen to v0.4.1 ([#233](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/233)) ([0e49cd2](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/0e49cd2028f219238eee9da1208b7d849191a97b))
* **deps:** update dependency net.onelitefeather.vulpes:vulpes-format to v0.4.0 ([#228](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/228)) ([d144e37](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/d144e37dc760567faac66258d1906abdde21df65))
* **deps:** update dependency net.onelitefeather.vulpes:vulpes-format to v0.4.1 ([#234](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/234)) ([f62b617](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/f62b617b80fcc33389b1b4b96b265357a7d0e040))
* **deps:** update maven.resolver to v2.0.25 ([#226](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/226)) ([8c708ec](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/8c708ecea0ccca44515c62866061cc07fb40fe03))
* **deps:** update maven.resolver to v2.0.26 ([#264](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/264)) ([49b6a85](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/49b6a85a91801dcd84fd3aaee436459f4194be3e))
* **deps:** update maven.resolver to v2.0.27 ([#281](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/281)) ([c443a4a](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/c443a4a27b7332328b8e9b0a8b511c9a4c877a6f))
* **release:** read the release snapshot from the backend content export ([#237](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/237)) ([9adc334](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/9adc33458d8e576908e0352f06ce9227c99f47f0))
* **release:** retry a failed base build once and log its output ([#231](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/231)) ([997eb79](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/997eb798f4794adfd1238f9e0465be8b1eac10ac))
* **release:** skip the base clone when the commit is cached and log clone failures ([#235](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/235)) ([6e78740](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/6e7874093fb7ab4b0d37fe96b7f2fbee9fc0f887))
* **release:** stop checking item model definitions against project assets ([#243](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/243)) ([ae92a62](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/ae92a62b8b1ea1818d754cd499975a69b10970ae))
* **release:** validate content references before a release ([#241](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/241)) ([a5b9023](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/a5b9023165d3b37179154a2270fc60aa24bde788))


### Code Refactoring

* **generator:** remove java generation and git integration ([#232](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/232)) ([33bbc98](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/33bbc982bb530987962b9205e3c6645c780fe35e))

## [2.0.0](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v1.0.0...v2.0.0) (2026-11-07)


### ⚠ BREAKING CHANGES

* **release:** GET /download and GET /generator/generate are removed; the editor uses GET /projects/{projectId}/local-build and POST /generator/release. POST /releases takes baseBranch and resolves the base commit itself.

### Features

* **release:** build and publish content releases from the editor against a vulpes-base branch ([#224](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/224)) ([eb6941f](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/eb6941f53fadfeb5495b08d9fe2fe5fcdff3317f))
* **release:** build the release snapshot from the backend api ([#213](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/213)) ([e18ad52](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/e18ad5294b2038303d72a45d7c7aa79170768af4))
* **release:** publish content data jar to reposilite ([#204](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/204)) ([019055b](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/019055b669dde346585c8892cda9f40e076ad2d7))


### Bug Fixes

* **config:** keep the scheme of the default backend url ([#225](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/225)) ([9739dde](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/9739dde4a7e8fcbf22cf85e892c8270a9d44d082))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.3.0 ([#200](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/200)) ([2f12e7b](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/2f12e7b9307608225cc07fdf28934623f2523760))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.4.0 ([#203](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/203)) ([34d0ace](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/34d0acecde383e996c6330b7e939e64566f49cc1))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.5.0 ([#205](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/205)) ([812abbd](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/812abbdd7923ab2497968892c5c4f7dc4c3d2473))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.6.0 ([#206](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/206)) ([aa15966](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/aa15966154905f50abf407bb4b2e25c6d7010110))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.7.0 ([#208](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/208)) ([2d33529](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/2d33529af9b1477240d09939635cbeb90ce4b409))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.8.0 ([#214](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/214)) ([7a3da79](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/7a3da7911afaf8a4d363ee8d5cdb38e2d2d1d343))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.9.0 ([#215](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/215)) ([700a2d7](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/700a2d7198f54b99653886488be6b24a77f57440))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.9.1 ([#217](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/217)) ([e1242d7](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/e1242d73e15c261dfed3eb16f0273d90f724eb6a))
* **deps:** update dependency org.eclipse.jgit:org.eclipse.jgit to v7.8.1.202611041320-r ([#216](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/216)) ([64f0a5a](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/64f0a5aaddef92af4f804d1a5bdc4a002a9602f7))

## [1.0.0](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v0.3.2...v1.0.0) (2026-10-19)


### ⚠ BREAKING CHANGES

* **advancement:** replace notification generator with advancement generator ([#181](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/181))

### Features

* **advancement:** replace notification generator with advancement generator ([#181](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/181)) ([027e717](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/027e717f8c9bd9008a814cff8b4584714a6981fb))
* **db:** migrate to PostgreSQL ([#157](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/157)) ([0a5232b](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/0a5232b2856dc72cc22b1bcb7d424624bf09b39b))
* **font:** generate bitmap font json and font registry ([3eeb464](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/3eeb464f7cdf247cc8447f7a2f4fba2c923890cf))
* **item:** generate item data components ([#179](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/179)) ([c7cc07e](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/c7cc07e01e26a7cda4d52794077efb53bbb7fda8))
* **sound:** generate sound registry and sounds json ([#182](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/182)) ([3eeb464](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/3eeb464f7cdf247cc8447f7a2f4fba2c923890cf))


### Bug Fixes

* **deps:** update dependency com.google.guava:guava to v33.7.2-android ([#165](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/165)) ([a8b0c74](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/a8b0c74d60a4aac3c6ceaf18f3e2432efca5c451))
* **deps:** update dependency com.google.guava:guava to v33.7.2-jre ([#169](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/169)) ([970262d](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/970262d4664349742debfb54e8254293705ec294))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.4 ([#154](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/154)) ([e554650](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/e55465046c83a7eee1f7d112a635c1f494ad0bb9))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.5 ([#156](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/156)) ([e58a524](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/e58a524b13b8868efbd59d1fdcc0ff08d2e93248))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.6 ([#166](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/166)) ([4676643](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/46766439a59ac78f9223ab887937f395a146a02f))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.7 ([#172](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/172)) ([c845651](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/c845651598d04f019f567fef9e80e5ab39324026))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.8 ([#174](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/174)) ([ee275d1](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/ee275d1436c2596bdfea6ea3c57d2e48e0031b56))
* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.9 ([#178](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/178)) ([5fb0e45](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/5fb0e4595526101d9328e46547da0708c64c8085))
* **deps:** update dependency net.onelitefeather:vulpes-model to v2.1.0 ([#161](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/161)) ([b43eaf9](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/b43eaf992bf8f0b4b12c0f440554d13816598564))
* **deps:** update dependency net.onelitefeather:vulpes-model to v2.2.0 ([#163](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/163)) ([1e80ece](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/1e80ececeb24e3083758ef7ddd3e92108158225b))
* **deps:** update dependency net.onelitefeather:vulpes-model to v2.3.0 ([#164](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/164)) ([a9f53aa](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/a9f53aaccfc5c22b2bd28a5ca170e797c8681f3e))
* **deps:** update dependency net.onelitefeather:vulpes-model to v2.3.1 ([#167](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/167)) ([66103e2](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/66103e2264598047ad16ebd79fa9db8f1dc99331))
* **deps:** update dependency net.onelitefeather:vulpes-model to v2.4.0 ([#170](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/170)) ([692c517](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/692c5171685465b2a2dd92de4e3994e26c87650a))
* **deps:** update dependency net.onelitefeather:vulpes-model to v2.4.1 ([#171](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/171)) ([2d8f589](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/2d8f5897b55a46be420b14fb87e7f2ea060a7471))
* **deps:** update dependency net.onelitefeather:vulpes-model to v2.5.0 ([#173](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/173)) ([3aac177](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/3aac177b4817da25161f3c2980531e6b606f72c6))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3 ([#175](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/175)) ([275365f](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/275365fae601f390c03985a54215d3179c0761b9))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.1.0 ([#193](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/193)) ([a134e30](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/a134e30e8410cb09a88aa8fd52cf96e5dbb754e0))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.1.1 ([#194](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/194)) ([3f8af16](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/3f8af16e20053114659b2876e21cc0c270f5fbe8))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.1.2 ([#195](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/195)) ([0027a8b](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/0027a8b59a519e779eea58bafe2596ca731ddf5a))
* **deps:** update dependency net.onelitefeather:vulpes-model to v3.2.0 ([#196](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/196)) ([f7c1bd4](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/f7c1bd4bf0432aa737ed93479c15520d930f415c))
* **deps:** update dependency org.eclipse.jgit:org.eclipse.jgit to v7.8.0.202609011348-r ([#160](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/160)) ([7d3b11e](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/7d3b11ebed7cf494affc900956b3c97a42e504db))
* **generator:** remove escaped placeholders in javapoet format strings ([#180](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/180)) ([b203f38](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/b203f382182b4b0397e5d03591e8fe80a7c9ef2a))

## [0.3.2](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v0.3.1...v0.3.2) (2026-08-25)


### Bug Fixes

* keep the url scheme in property defaults ([d689dc9](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/d689dc9995b8ca40716db497d0763f463d223ed1))

## [0.3.1](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v0.3.0...v0.3.1) (2026-08-25)


### Bug Fixes

* point mainClass at the renamed package ([#151](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/151)) ([a15afa7](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/a15afa7effdaac7b52626b4a921a6d89cda9da46))

## [0.3.0](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v0.2.0...v0.3.0) (2026-08-24)


### Features

* read from postgres and answer the chart's probes ([#148](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/148)) ([3e63c7f](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/3e63c7f7c0090cce01d9784a8427b5c36b7d79a7))


### Bug Fixes

* **deps:** update dependency net.onelitefeather:mycelium-bom to v1.8.3 ([#147](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/147)) ([54c7091](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/54c7091e33a0d4acc021f3c9109a288ef253ac93))

## [0.2.0](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v0.1.1...v0.2.0) (2026-08-24)


### Features

* **helm:** publish a chart alongside the image ([#143](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/143)) ([e6cbb09](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/e6cbb09888b31f58fe8dae714914467ed30f6d61))

## [0.1.1](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v0.1.0...v0.1.1) (2026-06-22)


### Bug Fixes

* **publish:** publish only the thin jar (dist artifacts exceed repo limit) ([#124](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/124)) ([c776624](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/c7766249257c4fe27b86b084a9785600c5dd42b5))
* **publish:** publish only the thin jar (dist tar/zip exceed repo limit) ([c776624](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/c7766249257c4fe27b86b084a9785600c5dd42b5))

## [0.1.0](https://github.com/OneLiteFeatherNET/vulpes-generator/compare/v0.0.1...v0.1.0) (2026-06-22)


### Features

* **ci:** adopt release-please (Maven/java) + chunked Docker publishing ([810a0e0](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/810a0e01c0ff2db03260d285d45ec4f315b860f6))
* **ci:** release-please (Maven/java) + chunked Docker publishing ([#117](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/117)) ([810a0e0](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/810a0e01c0ff2db03260d285d45ec4f315b860f6))
* **observability:** JSON/Loki logging + OpenTelemetry tracing ([#121](https://github.com/OneLiteFeatherNET/vulpes-generator/issues/121)) ([b9a79e8](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/b9a79e8b323ba4184bb6ea2b73e62ac64bfd7092))
* **observability:** structured JSON logging (Loki) + OpenTelemetry tracing ([b9a79e8](https://github.com/OneLiteFeatherNET/vulpes-generator/commit/b9a79e8b323ba4184bb6ea2b73e62ac64bfd7092))
