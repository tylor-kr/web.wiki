## 개요
HTML 엘리먼트가 가지고 있는 id, name 애트리뷰트의 네이밍 규칙을 설명한다.

## 출처
이 위키에 기술되는 HTML 태그와 태그의 타입은 w3c 표준에 준한다.
[HTML element tags](http://www.w3schools.com/tags/)

## 공통규칙
* 영어로만 시작한다.
* 네이밍은 영어, 숫자, 특수문자 '_'(이하 언더바) 로만 구성하며, 그 외에 언어와 특수문자는 사용하지 않는다.
```
(O) : form_wiki
(X) : 2form_wiki
```
* 네이밍은 '종류_역할'로 시작하고, 그 뒤에는 단어 단위로 언더바로 구분하여 작성한다. 역할은 생략 할 수 있다.
```
위키 정보를 수정하는 'form' : form_edit_wiki
<form id="form_edit_wiki">
...
</form>
```

```
새로운 위키 이름을 입력 받는 'text' 타입의 'input' : txt_wiki_nm
<input type="text" id="txt_wiki_nm">
```
* 네이밍에는 Prefix, Suffix 그리고 Subfix를 최대한 활용하며, 사용하고자 하는 것이 없을 때에는 추가 후 사용한다.

## Prefix
* `<form>` : form
* `<input type="text">` : txt
* `<input type="file">` : file
* `<input type="radio">` : rdo
* `<input type="submit">` : smt
* `<input type="hidden">` : hdd
* `<input type="checkbox">` : chb
* `<input type="password">` : pwd
* `<table>` : tbl
* `<thead>` : thd
* `<tbody>` : tbd
* `<span>`  : span

## 