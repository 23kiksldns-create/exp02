# CI-машина для тестов AUREVIX EXP02 Skylock

Публичный CI-репозиторий для тяжёлых проверок **EXP02 Skylock** (`tswetc/aurevix-exp02-skylock`) по «КРИТЕРИЯМ ГОТОВНОСТИ v3» и протоколу §13.
Запускается вручную (`workflow_dispatch`) через `qa/ci/ci.sh` с параметрами `snapshot` (тег релиза `snap-<commit>`) и `plan` (`smoke`, `full`, `safari` и др.).
