# OS2IoT-backend – test

This branch contains <https://github.com/itk-dev/OS2iot-backend/tree/feature/docker-setup-cleanup> with

1. https://github.com/itk-dev/OS2iot-backend/tree/feature/application-metadata
2. https://github.com/itk-dev/OS2iot-backend/tree/feature/application-contact-persons

on top and in that order.

``` shell name=build
# git remote add upstream https://github.com/itk-dev/OS2iot-backend || true
# git fetch upstream
# git reset --hard upstream/feature/docker-setup-cleanup

git remote add OS2iot https://github.com/OS2iot/OS2iot-backend || true
git fetch OS2iot
git reset --hard OS2iot/stage

git merge --no-ff upstream/feature/application-metadata
git merge --no-ff upstream/feature/application-contact-persons
```
