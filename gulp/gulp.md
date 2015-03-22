# GULP
[[TOC]]

프론트엔드 개발 시 빌드과정(Build Process)를 자동화할 빌드 시스템이다.
빌드과정은 크게 `Task`로 이루어져 있다.

- concat 
    - 여러 개로 나누어진 관련 파일을 합병
- init 
    - 빌드 과정에서 문법과 코딩 스타일 오류를 잡는다
- minify/unglify
    - js의 최적화를 돕는다
- image optimization
    - 이미지 최적화툴로 사용의 자동화를 돕는다
- watch
    - 파일의 변경사항을 추적해 추가 작업을 지정한다
- serve/preview
    - 내장된 서버와 Livereload/Browsersync와 같은 툴을 이용해 자동으로 리로딩하여 변경된 사항을 바로 볼 수 있게 한다.

크게 Grunt/Gulp가 사용된다. 

Gulp는 Nodejs의 Stream을 기반으로 하는 빌드 시스템이다. 예를 들어, 읽어들인 파일의 내용을 pipe로 바로 다른 task에 전달이 가능한 구조다. 또한 설정 기반이 아니라 js(nodejs) 코드로 task의 작업을 실행시킬 수 있다. 따라서 js 코딩을 할 줄 아는 사람이면 쉽게 접근할 수 있는 것이 장점이다. 또한 Grunt는 내장된 task가 없는 반면 gulp는 기본적인 task에 대해서는 지원한다. 따라서 전역으로 설치하면 별도 설치 과정이 필요없다.




## 참고자료
- [gulpjs.com](http://gulpjs.com/)
- [Grunt and Gulp, Build Your project](http://webframeworks.kr/getstarted/grunt-and-gulp/)