Springのサンプルプログラム集
========================

* SpringBoot Thymeleaf Groovy
* 開発スピード Groovyによる開発スピード向上
* 保守性　ロジックの簡潔な記述による保守性の向上
* 型安全　コンパイル言語の特性を活かした型安全な開発


test-boot-web-02
-------------------

* Thymeleaf
* 選択式

```
    <body th:object="${parentObject}">
      <div th:object="*{hoge.name}">
        <p>Name: <span th:text="*{name}">ななし</span></p>
      </div>
    </body>
```


test-boot-web-04
------------------
* 以下のように、SpringBeanを使って、動的に入力フォームを出力する汎用的なメソッドを作成したが、あくまで文字列としての入力フォームが作り出されるだけで、SpringMVCに入力フォームに指定された値が連携されたなかった。

```
<div th:utext="${@inputFieldBean.html('policyNo','証券番号','SK0000001')}">Header</div>
<div th:utext="${@inputFieldBean.html('customerName','契約者氏名ｶﾅ','損保太郎')}">Header</div>
<div th:utext="${@inputFieldBean.html('customerAddress','契約者住所ｶﾅ ','東京都％')}">Header</div>
<div th:utext="${@inputFieldBean.html('contractStartDate','保険始期日','2017/4/1')}">Header</div>
<div th:utext="${@inputFieldBean.html('productCode','商品コード','THEカラダ')}">Header</div>
↓

```


test-boot-web-05
------------------

* th:fragmnetを使って入力フォームを部品化した例。th:fragmentの一部を可変にしたので、同じ部品にパラメータを渡して別々のフォームを作成することができる。
```
<!-- 部品 -->
<div th:fragment="my_text_field(field_name,field_id,place_holder)">
  <div class="ui labeled input"><div class="ui label" th:text="${field_name}">Field Name</div>
    <input type="text" th:field="*{myMap[__${field_id}__]}"  th:placeholder="${place_holder}"></input>
  </div>
</div>

<!-- 呼び出し -->
<div th:replace="simple/05-enquiry-sample-parts :: my_text_field ('証券番号','policyNo','SK001')"></div>

<!-- レンダリング結果 -->
  <div class="ui labeled input"><div class="ui label">証券番号</div>
    <input type="text" placeholder="SK001" id="myMappolicyNo" name="myMap[policyNo]" value="" />
  </div>
```