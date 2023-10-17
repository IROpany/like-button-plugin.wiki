Welcome to the like-button-posts-plugin wiki!

**PHP**

プラグイン情報:
プラグイン情報（プラグインの名前、説明、バージョン、作者など）はプラグインファイルの冒頭に配置されています。

スタイルとスクリプトのエンキュー:
my_enqueue_scripts_and_styles 関数はWordPressにスクリプトとスタイルを読み込むように指示します。この部分は wp_enqueue_script 関数と wp_enqueue_style 関数を使用して、jQueryやカスタムのJavaScriptファイル、およびCSSファイルを読み込むために必要です。

AJAX関数:
my_like_button_ajax 関数は、いいねボタンのクリックを処理するAJAX関数です。セキュリティのチェックが行われています。ユーザーの投稿にいいねを追加し、新しいいいねの数を返します。

AJAXアクションの登録:
add_action 関数を使用して、AJAXアクションを登録します。これにより、AJAXリクエストを処理する関数が呼び出されます。ログインユーザーと非ログインユーザーの両方を対象とする2つのアクションが登録されています。

AJAX URLとnonceのスクリプト読み込み:
my_enqueue_ajax_params 関数では、スクリプト内で使用されるデータを提供します。これにはAJAXのURLとセキュリティ nonce が含まれています。wp_localize_script 関数を使用してこれらのデータをスクリプトに渡します。

投稿にいいねボタンを追加:
my_add_like_button 関数では、投稿のコンテンツにいいねボタンを追加します。この部分は、投稿ページにいいねボタンを表示するためのものです。

フィルタの登録:
add_filter 関数を使用して、my_add_like_button 関数を the_content フィルタに追加します。これにより、コンテンツにいいねボタンが追加されます。
