# Rails Todo Application Architecture Explanation

Rails初心者の方に向けて、このTodoアプリがどのように動いているか解説します。
Railsは **MVC (Model-View-Controller)** というアーキテクチャを採用しており、それぞれの役割が明確に分かれています。

## 1. 全体の流れ (Request Flow)

ブラウザで `http://localhost:3000/` にアクセスした時の流れは以下のようになります。

1.  **Browser**: ユーザーがURLにアクセス。
2.  **Router**: URLを見て、どの「Controller」のどの「Action」に処理を渡すか決定します。
3.  **Controller**: 必要なデータを「Model」から取得し、「View」に渡す準備をします。
4.  **Model**: データベースとやり取りをしてデータを操作します。
5.  **View**: データを元にHTMLを生成し、ブラウザに返します。

---

## 2. 各コンポーネントの役割

### A. Router (`config/routes.rb`)
「受付係」です。URLと処理の対応表を持っています。

```ruby
Rails.application.routes.draw do
  resources :todos
  root "todos#index"
end
```
- `resources :todos`: Todoに関する標準的な機能（一覧、作成、編集、削除など）へのルートを一括で作ります。
- `root "todos#index"`: トップページ (`/`) にアクセスが来たら、`todos` コントローラーの `index` アクションを呼ぶという設定です。

### B. Controller (`app/controllers/todos_controller.rb`)
「司令塔」です。Routerから指示を受け、ModelとViewを連携させます。

```ruby
class TodosController < ApplicationController
  def index
    @todos = Todo.all
  end
  # ...
end
```
- `def index`: `index` アクション（処理の単位）です。
- `@todos = Todo.all`: `Todo` モデルを使って、データベースから全てのTodoデータを取得し、`@todos` という変数に入れています。この `@` がついた変数は、Viewで使うことができます。

### C. Model (`app/models/todo.rb`)
「データ管理者」です。データベースとのやり取りを一手に引き受けます。

```ruby
class Todo < ApplicationRecord
end
```
- `ApplicationRecord` を継承することで、自動的にデータベースへの保存(`save`)、検索(`find`, `all`)、削除(`destroy`)などの便利な機能が使えるようになっています。
- 具体的なデータの形（カラム）は `db/schema.rb` で管理されています。
    - `string "title"`: タイトル
    - `boolean "completed"`: 完了状態

### D. View (`app/views/todos/index.html.erb`)
「画面作成係」です。HTMLを作ってユーザーに見せます。

```erb
<% @todos.each do |todo| %>
  <div>
    <%= todo.title %>
  </div>
<% end %>
```
- Controllerで用意された `@todos` を受け取り、1つずつ取り出して表示しています。
- `<%= ... %>`: Rubyのコードの結果をHTMLに埋め込むための記法です。

---

## 3. 具体的な動作例：「新規作成」の流れ

1.  **画面表示**: ユーザーが「New Task」をクリック (`/todos/new`)。
    - Router -> `todos#new` -> `new.html.erb` -> フォームが表示される。
2.  **データ送信**: フォームに入力して「Create Todo」をクリック。
    - ブラウザが `POST /todos` というリクエストを送る。
3.  **保存処理**: Routerが `POST` を見て `todos#create` を呼び出す。
    ```ruby
    def create
      @todo = Todo.new(todo_params) # フォームのデータから新しいTodoを作成
      if @todo.save                 # データベースに保存
        redirect_to @todo           # 成功したら詳細画面へ移動
      end
    end
    ```

これがRailsアプリの基本的な動きです。「リクエストを受ける → データを用意する → 画面を作る」というサイクルで動いています。
