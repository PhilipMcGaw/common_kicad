# Common KiCAD Template

<div align="center">

[![Software License: CC BY-NC-SA](https://img.shields.io/badge/License-CC_BY--NC--SA-purple.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Hardware: CERN-OHL-S](https://img.shields.io/badge/License-CERN--OHL--S--2.0-purple)](https://gitlab.com/ohwr/project/cernohl/-/wikis/uploads/819d71bea3458f71fba6cf4fb0f2de6b/cern_ohl_s_v2.txt)
[![KiCAD](https://badgen.net/badge/icon/KiCAD?icon=kicad&label)](https://kicad.org/)
<!-- removed as not used in this repo ![Fusion 360](https://badgen.net/badge/icon/FUSION%20360?icon=autodesk&label) -->

</div>

This library package owes a great deal of thanks to [DevTank](https://devtank.co.uk/). It is heavily inspired by their KiCad common repository [https://github.com/devtank-ltd/kicad_devtank_common](repo).

## KiCAD Setup Notes

`git submodule add https://github.com/PhilipMcGaw/common_kicad KiCAD/Common`




### other notes

update submodule

git submodule update --recursive --remote

Add the submodule

rm -r KiCAD/Common
git add -A
git commit -m "remove standalone common folder"
git push
git submodule add https://github.com/PhilipMcGaw/common_kicad KiCAD/Common
git add -A
git commit -m "Submodule common folder"
git push