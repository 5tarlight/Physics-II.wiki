# Physics II
이 레포는 HYUH12 30501의 물리학II를 위해 작성되었습니다. 모든 코드와 내용은 직접 작성하였고, 고등학교 물리학II의 내용에 중점을 두고 있습니다. 추후 보고서 작성을 용이하게 하기 위해 개발 과정에서의 세부적인 내용을 기록합니다.

## 개요
이 프로젝트에서는 물리학II 과정의 힘과 운동을 중심으로 물리학I보다 역동적인 힘이 물체에 미치는 영향을 시뮬레이션합니다. 물리학II를 벗어나는 내용은 다루지 않고 공기저항, 마찰, 물체의 크기 등은 전부 무시합니다. 이 프로젝트는 비록 물리엔진을 구현하는 것이 제목이지만 실제 물리현상과 비슷하게 만드는 것이 아닌 물리학II의 힘과 물체의 상호작용만을 다룹니다. 이 프로젝트의 핵심 기능은 어떤 물체에 어떤 힘을 가할 때 해당 물체의 운동을 시뮬레이션 하는 것입니다.

## 개발 및 작동 환경
어떤 물체를 눈으로 직접 보기 위해 GUI가 필요합니다. 다른 방법도 많지만 물리학II의 내용 구현에 중점을 두기 위해 생각할 것이 적은 HTML와 Javascript, CSS (Web3)를 이용해 진행합니다. HTML은 크롬 111버전과 MacOS Ventura, Mac mini M1 환경에서 테스트 되었습니다.

Key | Value
-- | --
Google Chrome | 111.0.5563.146 (Official Build) (arm64)
Revision | 2b5ec366bb5b68dacca9719d5d83cb7e61fb6431-refs/branch-heads/5563@{#1238}
OS | macOS Version 13.2.1 (Build 22D68)
JavaScript | V8 11.1.277.17
User Agent | Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/111.0.0.0 Safari/537.36
Command Line | /Applications/Google Chrome.app/Contents/MacOS/Google Chrome --flag-switches-begin --flag-switches-end
Executable Path | /Applications/Google Chrome.app/Contents/MacOS/Google Chrome
Linker | lld

## 기록 방식
개발이 점점 진행됨에 맞춰 세부 사항 등을 상세히 기록합니다.

## 작성자
5tarlight (YEAHx4, HYUH12 30501)