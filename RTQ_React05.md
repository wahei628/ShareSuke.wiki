https://www.notion.so/05_-5add9440a44c4c6dbfdd35269b5ea71c

<p>&lt;aside&gt;
📎 目次</p>
<hr>
<p>&lt;/aside&gt;</p>
<h1><strong>ブランチ</strong></h1>
<p><code>05_todo_detail</code></p>
<hr>
<h1><strong>学習の意識ポイント</strong></h1>
<ul>
<li>useCallbackフックとuseRefフックの機能</li>
<li>コンポーネント、型定義の復習</li>
<li>カスタムフックの実装</li>
</ul>
<hr>
<h1><strong>実践フェーズ</strong></h1>

1. ItemCardコンポーネントに置き換える (https://www.notion.so/1-ItemCard-99440e12b46d473e83119eb74333432b?pvs=21)
--
2: ItemCardコンポーネントの実装 (https://www.notion.so/2-ItemCard-542f8be6245b4fdfb881f9084fd53d94?pvs=21)


<h2><strong>1. ItemCardコンポーネントに置き換える</strong></h2>
<h3>⇒ Todo1つ1つをItemCardとしてコンポーネントに切り出す</h3>
<blockquote>
<p>先にindex.tsxファイルにItemCardコンポーネントを作成する想定でコードを書いていく。
このコンポーネントはToDoを1つ1つ表示するためのもの。
下記のようにimport文を追加して、該当箇所を置き換える。</p>
</blockquote>
<p>[ app/javascript/react/features/todos/index.tsx ] を以下のように書き換える</p>
<pre><code class="language-tsx">import React, { useState } from &quot;react&quot;;

import { Item, Category } from &quot;./types&quot;;

import ItemCard from &quot;./components/ItemCard&quot;;  // 追加

// 省略

  return (
    &lt;div className=&quot;my-4 flex max-h-[90%] overflow-x-auto&quot;&gt;
      {categories.map((category) =&gt; (
        &lt;div
          key={category.id}
          className=&quot;ml-4 max-h-[100%] flex-none self-start overflow-y-auto rounded border border-gray-200 bg-base-300&quot;
        &gt;
          &lt;div className=&quot;sticky top-0 z-10 flex rounded bg-base-300 p-2&quot;&gt;
            &lt;div className=&quot;flex-1&quot;&gt;{category.name}&lt;/div&gt;
          &lt;/div&gt;
          &lt;div
            className=&quot;min-h-[100px] w-[350px]&quot;
          &gt;
            {filteredItems(category.id).map((item) =&gt; (
              &lt;div key={item.id}&gt;
              // ここから変更
                &lt;ItemCard
                  item={item}
                /&gt;
              // ここまで変更
              &lt;/div&gt;
            ))}
          &lt;/div&gt;
        &lt;/div&gt;
      ))}
    &lt;/div&gt;
  );
</code></pre>
<p>元の [ app/javascript/react/features/todos/index.tsx ]</p>
<pre><code class="language-tsx">import React, { useState } from &quot;react&quot;; // feature/04 追加
import { Item, Category } from &quot;./types&quot;; // feature/04 追加
import ItemCard from &quot;./components/ItemCard&quot;;  // 追加

// 初期アイテムモックリストの定義
const initialItems = [
  { id: 1, title: 'アイテム1', content: 'アイテム1', category: 'NoStatus', assignee: '未割り当て', position: 10, category_id: 1},
  { id: 2, title: 'アイテム2', content: 'アイテム2', category: 'NoStatus', assignee: '未割り当て', position: 20, category_id: 1 },
  { id: 3, title: 'アイテム3', content: 'アイテム3', category: 'NoStatus', assignee: 'らんてくん', position: 30, category_id: 1 },
  { id: 4, title: 'アイテム4', content: 'アイテム4', category: 'NoStatus', assignee: '未割り当て', position: 40, category_id: 1 },
  { id: 5, title: 'アイテム5', content: 'アイテム5', category: 'NoStatus', assignee: 'らんくん', position: 50, category_id: 1 },
  { id: 6, title: 'アイテム6', content: 'アイテム6', category: 'NoStatus', assignee: '未割り当て', position: 60, category_id: 1 },
  { id: 7, title: 'アイテム7', content: 'アイテム7', category: 'NoStatus', assignee: '未割り当て', position: 70, category_id: 1 },
  { id: 8, title: 'アイテム8', content: 'アイテム8', category: 'NoStatus', assignee: '未割り当て', position: 80, category_id: 1 },
  { id: 9, title: 'アイテム9', content: 'アイテム9', category: 'InProgress', assignee: '未割り当て', position: 10, category_id: 3 },
  { id: 10, title: 'アイテム10', content: 'アイテム10', category: 'Done', assignee: '未割り当て', position: 10, category_id: 4 }
];
// 初期カテゴリーモックリストの定義
const initialCategories = [
  { id: 1, name: 'NoStatus'},
  { id: 2, name: 'Backlog'},
  { id: 3, name: 'InProgress'},
  { id: 4, name: 'Done'}
];

export default function Todos() {
  const [items, setItems] = useState&lt;Item[]&gt;(initialItems);
  const [categories, setCategories] = useState&lt;Category[]&gt;(initialCategories);

  const filteredItems = (categoryId: number) =&gt; {
    return items
      .filter(
        (item) =&gt;
          item.category_id === categoryId
      ).sort((a, b) =&gt; a.position - b.position)
  }

  return (
    &lt;div className=&quot;my-4 flex max-h-[90%] overflow-x-auto&quot;&gt;
      {categories.map((category) =&gt; (
        &lt;div
          key={category.id}
          className=&quot;ml-4 max-h-[100%] flex-none self-start overflow-y-auto rounded border border-gray-200 bg-base-300&quot;
        &gt;
          &lt;div className=&quot;sticky top-0 z-10 flex rounded bg-base-300 p-2&quot;&gt;
            &lt;div className=&quot;flex-1&quot;&gt;{category.name}&lt;/div&gt;
          &lt;/div&gt;
          &lt;div
            className=&quot;min-h-[100px] w-[350px]&quot;
          &gt;
            {filteredItems(category.id).map((item) =&gt; (
              &lt;div key={item.id}&gt;
							  &lt;div className=&quot;m-2 rounded border border-gray-200 bg-base-100 hover:bg-base-200&quot;&gt;
							    &lt;div className=&quot;relative flex min-h-[80px] flex-col&quot;&gt;
							        &lt;div className=&quot;link m-2 mr-10 break-words text-sm&quot;&gt;{item.title}&lt;/div&gt;
							    &lt;/div&gt;
							  &lt;/div&gt;
							&lt;/div&gt;    
            ))}
          &lt;/div&gt;
        &lt;/div&gt;
      ))}
    &lt;/div&gt;
  );
}

</code></pre>
<blockquote>
<p>変更した箇所</p>
<ol>
<li>
<p>import</p>
<pre><code class="language-tsx">import ItemCard from &quot;./components/ItemCard&quot;;  // 追加
</code></pre>
<p>ItemCard コンポーネントを から ItemCard 関数を インポート</p>
<blockquote>
<p>{ 波括弧 }  をつけていないので、これから ItemCard コンポーネントを作成するが、そのときに default export とする</p>
</blockquote>
</li>
<li>
<p>コンポーネント関数の呼び出し &amp; props ⇒ Item  を設定</p>
<pre><code class="language-tsx">&lt;ItemCard item={item}/&gt;
</code></pre>
<p>⇒ props とは、任意の名前で設定しておける渡す引数みたいなもの。</p>
<p>オブジェクト方式で複数個設定しておける。( 気がする )</p>
</li>
</ol>
</blockquote>
<p>after</p>
<pre><code class="language-tsx">&lt;div key={item.id}&gt;

  &lt;ItemCard item={item}/&gt;
  
  
&lt;/div&gt;
</code></pre>
<p>before</p>
<pre><code class="language-tsx">&lt;div key={item.id}&gt;
  &lt;div className=&quot;m-2 rounded border border-gray-200 bg-base-100 hover:bg-base-200&quot;&gt;
    &lt;div className=&quot;relative flex min-h-[80px] flex-col&quot;&gt;
        &lt;div className=&quot;link m-2 mr-10 break-words text-sm&quot;&gt;{item.title}&lt;/div&gt;
    &lt;/div&gt;
  &lt;/div&gt;
&lt;/div&gt;    
</code></pre>
<p>この、before のゴチャついている &lt;div&gt;&lt;/div&gt; の部分をコンポーネント化する。次。</p>
<hr>
<h2><strong>2: ItemCardコンポーネントの実装</strong></h2>
<ol>
<li>
<p>コンポーネントファイルを作成する</p>
<p>[ app/favascritpt/featrues/todos/components/ItemCard.tsx ]</p>
<pre><code class="language-tsx">app 
 └-- javascript 
				└----- react                         
								 ├----- entrypoints  
								 │           └----- todo_app.tsx
								 └----- features
														 |
													 todos	 
														 ├------ index.tsx
													   ├------ types ---- index.ts
													   └------ components --- ItemCard.tsx
													   
</code></pre>
</li>
<li>
<p>コードを書く</p>
<p>&lt;aside&gt;
📌 カリキュラムのコードをコピペする前の整理</p>
<hr>
<p>① 取り敢えず書いてみよう</p>
<p>[ app/favascritpt/featrues/todos/components/ItemCard.tsx ]</p>
<pre><code class="language-tsx">import React from &quot;react&quot;;

export const ItemCard =(props) =&gt; {
return (
	&lt;div className=&quot;m-2 rounded border border-gray-200 bg-base-100 hover:bg-base-200&quot;&gt;
    &lt;div className=&quot;relative flex min-h-[80px] flex-col&quot;&gt;
        &lt;div className=&quot;link m-2 mr-10 break-words text-sm&quot;&gt;{item.title}&lt;/div&gt;
    &lt;/div&gt;
  &lt;/div&gt;
	);
};
</code></pre>
<blockquote>
<p>･ ItemCard 関数を インポートするようにかいたので、ItemCard 関数を定義
･ とりあえず 引数は Udemy と同じように ( props ) としてみた。</p>
</blockquote>
<p>これで、取り敢えず前の “ゴチャついている&lt;div&gt;タグ” をコンポーネント化できた。</p>
<p>しかし、これは React の書き方であり、TypeScript の強みである｢型の管理｣ ができていない。次。</p>
<hr>
<p>■ TypeScript の強みである｢型の管理｣ をする</p>
<p>② interface を使用して ジェネリック型を作成する</p>
<pre><code class="language-tsx">interface ItemCardProps {
  item: Item;  // `item` は `Item` 型
}
</code></pre>
<p><strong>∴</strong> 全体のコードは以下のようになる</p>
<p>[ app/favascritpt/featrues/todos/components/ItemCard.tsx ]</p>
<pre><code class="language-tsx">import React from 'react';
import { Item } from '../types';

interface ItemCardProps {
  item: Item;  // `item` は `Item` 型
}

// `React.FC&lt;ItemCardProps&gt;` を使用して、props が `ItemCardProps` 型であることを保証
export const ItemCard: React.FC&lt;ItemCardProps&gt; = ({ item }) =&gt; {
  return (
    &lt;div className=&quot;m-2 rounded border border-gray-200 bg-base-100 hover:bg-base-200&quot;&gt;
      &lt;div className=&quot;relative flex min-h-[80px] flex-col&quot;&gt;
        &lt;div className=&quot;link m-2 mr-10 break-words text-sm&quot;&gt;{item.title}&lt;/div&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  );
}; 
</code></pre>
<hr>
<ul>
<li>
<p>[ 備考 ] React.FC ⇒ React Function Component</p>
<hr>
<p><code>React.FC</code> は「Function Component」の略で、Reactの関数コンポーネントを定義する際に使用する型です。これは、TypeScriptでReactコンポーネントを定義する際に、そのコンポーネントのpropsに型安全を提供するためによく使われます。</p>
<h3><code>React.FC</code>の利点</h3>
<ol>
<li><strong>明示的な型定義</strong>：コンポーネントが受け取るpropsの型を明確にすることができます。</li>
<li><strong>childrenのサポート</strong>：<code>React.FC</code>を使用すると、自動的に<code>children</code>プロパティがprops型に含まれるため、子要素を持つことができます。</li>
<li><strong>デフォルトの型</strong>：<code>React.FC</code>は<code>React.FunctionComponent</code>の略で、デフォルトの型として<code>PropsWithChildren&lt;T&gt;</code>を使用します。これにより、<code>children</code> propが含まれることを意味します。</li>
</ol>
<h3>コンポーネントの型定義例</h3>
<pre><code class="language-tsx">import React from 'react';
import { Item } from '../types';

interface ItemCardProps {
  item: Item;
}

// React.FC を使用して関数コンポーネントを定義
const ItemCard: React.FC&lt;ItemCardProps&gt; = ({ item }) =&gt; {
  return (
    &lt;div className=&quot;m-2 rounded border border-gray-200 bg-base-100 hover:bg-base-200&quot;&gt;
      &lt;div className=&quot;relative flex min-h-[80px] flex-col&quot;&gt;
        &lt;div className=&quot;link m-2 mr-10 break-words text-sm&quot;&gt;{item.title}&lt;/div&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  );
};

export default Item-1 Card;

</code></pre>
<h3><code>React.FC</code> を使うかどうか</h3>
<p><code>React.FC</code> の使用は推奨されるスタイルの一つですが、必ずしも必要とされるわけではありません。特に、コンポーネントが <code>children</code> を受け取らない場合や、より単純な型定義が適している場合は、普通の関数としてコンポーネントを定義することもあります。その場合、型定義を直接関数のパラメータに適用することで、同様の型安全を提供することができます。</p>
<p>例：</p>
<pre><code class="language-tsx">interface ItemCardProps {
  item: Item;
}

// 通常の関数として型を直接適用
const ItemCard = ({ item }: ItemCardProps) =&gt; {
  return (
    &lt;div className=&quot;m-2 rounded border border-gray-200 bg-base-100 hover:bg-base-200&quot;&gt;
      &lt;div className=&quot;relative flex min-h-[80px] flex-col&quot;&gt;
        &lt;div className=&quot;link m-2 mr-10 break-words text-sm&quot;&gt;{item.title}&lt;/div&gt;
      &lt;/div&gt;
    &lt;/div&gt;
  );
};

export default ItemCard;

</code></pre>
<p>どの方式を選択するかは、プロジェクトのスタイルガイドやチームの好み、または特定のケースに応じた技術的な要件によって異なります。</p>
</li>
</ul>
<hr>
<p>&lt;/aside&gt;</p>
<p>カリキュラムの配布コードをコピペしてみる</p>
<pre><code class="language-tsx">import React from &quot;react&quot;;
import Modal from &quot;./ui/Modal&quot;; // 後ほど実装
import useModal from &quot;../hooks/useModal&quot;; // 後ほど実装
import { Item } from &quot;../types&quot;;

interface ItemCardProps {
  item: Item;
}

export default function ShowItem({
  item,
} : ItemCardProps) {
  const { modalRef, openModal } = useModal(); // 後ほど実装
  return (
    &lt;div&gt;
      &lt;div className=&quot;m-2 rounded border border-gray-200 bg-base-100 hover:bg-base-200&quot;&gt;
        &lt;div className=&quot;relative flex min-h-[80px] flex-col&quot;&gt;
          &lt;div className=&quot;link m-2 mr-10 break-words text-sm&quot;onClick={openModal}&gt;{item.title}&lt;/div&gt;
        &lt;/div&gt;
      &lt;/div&gt;
      &lt;Modal modalRef={modalRef}&gt;
        &lt;div className=&quot;flex&quot;&gt;
          &lt;h3 className=&quot;my-2 flex-1 border-b border-gray-300 text-3xl font-bold&quot;&gt;
            Show
          &lt;/h3&gt;
        &lt;/div&gt;
        &lt;div className=&quot;mb-2 text-lg&quot;&gt;Title&lt;/div&gt;
        &lt;div className=&quot;rounded-lg border border-solid border-gray-300&quot;&gt;
          &lt;div className=&quot;m-2 mx-4&quot;&gt;{item.title}&lt;/div&gt;
        &lt;/div&gt;
        &lt;div className=&quot;mb-2 text-lg&quot;&gt;Content&lt;/div&gt;
        &lt;div className=&quot;rounded-lg border border-solid border-gray-300 pb-10 text-sm&quot;&gt;
          &lt;div className=&quot;m-2 mx-4&quot;&gt;{item.content}&lt;/div&gt;
        &lt;/div&gt;
        &lt;div className=&quot;mb-2 text-lg&quot;&gt;Assignee&lt;/div&gt;
        &lt;div className=&quot;badge badge-outline badge-lg&quot;&gt;{item.assignee}&lt;/div&gt;
      &lt;/Modal&gt;
    &lt;/div&gt;
  );
}
</code></pre>
<p><code>interface ItemCardProps</code>で型を定義することで、propsで渡されてきた情報に問題ないかをチェックしてくれる</p>
<p>変わり果ててて何がなんだか… きっと後でわかるんだろう。次。</p>
</li>
</ol>
<hr>
<h2><strong>3. モーダル機能の実装手順</strong></h2>
<p>ちゅうもーく !!!!!  ItemCard.tsxのコンポーネントのコード !!!!</p>
<pre><code class="language-tsx">&lt;Modal modalRef={modalRef}&gt;
// 省略
&lt;/Modal&gt;
</code></pre>
<p><code>&lt;Modal&gt;</code>で</p>
<p>詳細情報が囲まれているッ !!</p>
<p>UIライブラリのDaisyUIを利用してモーダルのコンポーネントを実装</p>
<p>｢モーダル外をクリックすることでモーダルウィンドウを閉じる ｣</p>
<p>これを作成していく。</p>
<p>下記はモーダル表示のbuttonの要素と表示させるモーダルのdialogの要素 ( daisyUI )</p>
<pre><code class="language-tsx">&lt;button className=&quot;btn&quot; onClick={()=&gt;document.getElementById('my_modal_2').showModal()}&gt;open modal&lt;/button&gt;
&lt;dialog id=&quot;my_modal_2&quot; className=&quot;modal&quot;&gt;
  &lt;div className=&quot;modal-box&quot;&gt;
    &lt;h3 className=&quot;font-bold text-lg&quot;&gt;Hello!&lt;/h3&gt;
    &lt;p className=&quot;py-4&quot;&gt;Press ESC key or click outside to close&lt;/p&gt;
  &lt;/div&gt;
  &lt;form method=&quot;dialog&quot; className=&quot;modal-backdrop&quot;&gt;
    &lt;button&gt;close&lt;/button&gt;
  &lt;/form&gt;
&lt;/dialog&gt;
</code></pre>
<p>↓</p>
<p>↓   変更</p>
<p>↓</p>
<p>UI的に<code>&lt;dialog&gt;</code>部分を変更</p>
<p><code>&lt;div className=&quot;modal-box h-2/3&quot;&gt;</code>の要素内がモーダルウィンドウの中身になるので、モーダル内に表示させる要素は共通化できるように children を使用する。</p>
<p>childrenプロパティを使用して、モーダル内に表示させる要素を共通化。</p>
<pre><code class="language-tsx">    &lt;dialog ref={modalRef} className=&quot;modal&quot;&gt;
      &lt;div className=&quot;modal-box h-2/3&quot;&gt;
        {children}
        &lt;form method=&quot;dialog&quot;&gt;
          &lt;button className=&quot;btn btn-circle btn-ghost btn-sm absolute right-2 top-2&quot;&gt;
            ✕
          &lt;/button&gt;
        &lt;/form&gt;
      &lt;/div&gt;
      &lt;form method=&quot;dialog&quot; className=&quot;modal-backdrop&quot;&gt;
        &lt;button&gt;close&lt;/button&gt;
      &lt;/form&gt;
    &lt;/dialog&gt;
</code></pre>
<p>下記のコード部分で、画面外クリックした場合でもモーダルを閉じることができる。</p>
<pre><code class="language-tsx">&lt;form method=&quot;dialog&quot; className=&quot;modal-backdrop&quot;&gt;
  &lt;button&gt;close&lt;/button&gt;
&lt;/form&gt;
</code></pre>
<hr>
<h2>4. <strong>モーダルコンポーネントの実装</strong></h2>
<h3>モーダルコンポーネントを作成する</h3>
<p>ファイル作成</p>
<p>app/javascript/react/features/todos/components/Modal/ui/Modal.tsx</p>
<pre><code class="language-tsx">app 
 └-- javascript 
				└----- react                         
								 ├----- entrypoints  
								 │           └----- todo_app.tsx
								 └----- features
														 |
													 todos	 
														 ├------ index.tsx
													   ├------ types ---- index.ts
													   └------ components --- ItemCard.tsx
  													 	  			   │
  													  				   ui 
  													  				   └---- Modal.tsx
</code></pre>
<p>コード写し</p>
<p>[ app/javascript/react/features/todos/components/Modal/ui/Modal.tsx ]</p>
<pre><code class="language-tsx">import React from 'react'

type Props = {
  children: React.ReactNode
  modalRef: React.RefObject&lt;HTMLDialogElement&gt;
}

export default function Modal({ children, modalRef }: Props) {
  return (
    &lt;dialog ref={modalRef} className=&quot;modal&quot;&gt;
      &lt;div className=&quot;modal-box h-2/3&quot;&gt;
        {children}
        &lt;form method=&quot;dialog&quot;&gt;
          &lt;button className=&quot;btn btn-circle btn-ghost btn-sm absolute right-2 top-2&quot;&gt;
            ✕
          &lt;/button&gt;
        &lt;/form&gt;
      &lt;/div&gt;
      &lt;form method=&quot;dialog&quot; className=&quot;modal-backdrop&quot;&gt;
        &lt;button&gt;close&lt;/button&gt;
      &lt;/form&gt;
    &lt;/dialog&gt;
  )
}

</code></pre>
<blockquote>
<p>💡</p>
<p>これだけではまだ、モーダルを使用は❌
⇒ モーダルの表示/非表示を状態管理する機能が必要だから。</p>
<p>⭐ それがコード上の</p>
<pre><code class="language-tsx">modalRef
</code></pre>
<p>というカスタム hooks になる。</p>
<p>⇒⇒⇒  ここでは、｢ 定義しただけ ｣ という認識で OK ??</p>
<hr>
<ul>
<li>
<p>色々きになるとこ</p>
<p>アロー関数で書くと、こうなる</p>
<pre><code class="language-tsx">const Modal = ({ children, modalRef }: Props) =&gt; {
		// 省略
};
default export Modal
</code></pre>
<p>型をまとめる</p>
<pre><code class="language-tsx">type Props = {
  children: React.ReactNode
  modalRef: React.RefObject&lt;HTMLDialogElement&gt;
}
</code></pre>
<p>オブジェクトにして、型をまとめる。</p>
<p>React.ReactNode、React.RefObject&lt;HTMLDialogElement&gt;
こいつらは、React を使う上で便利にするように作られた型、使用される型、という認識で今はOKだと思う。</p>
<hr>
</li>
</ul>
<hr>
<p>はい次。</p>
</blockquote>
<hr>
<p>ファイルを作成</p>
<p>app/javascript/react/features/todos/components/Modal/hooks/useModal.ts</p>
<pre><code class="language-tsx">app 
 └-- javascript 
				└----- react                         
								 ├----- entrypoints  
								 │           └----- todo_app.tsx
								 └----- features
														 |
													 todos	 
														 ├------ index.tsx
													   ├------ types ---- index.ts
													   ├------ components --- ItemCard.tsx
  													 │				   │
  													 │				   ui 
  													 │ 				   └---- Modal.tsx
  										  	  hooks
  										  	   └------ useModal.ts
</code></pre>
<p>コード写し</p>
<p>[ app/javascript/react/features/todos/components/Modal/hooks/useModal.ts ]</p>
<pre><code class="language-tsx">import { useRef, useCallback } from 'react'

export default function useModal() {
  const modalRef = useRef&lt;HTMLDialogElement&gt;(null)

  const openModal = useCallback(() =&gt; {
    const modal = modalRef.current
    if (modal &amp;&amp; modal.showModal) {
      modal.showModal()
    }
  }, [])

  const closeModal = useCallback(() =&gt; {
    const modal = modalRef.current
    if (modal &amp;&amp; modal.close) {
      modal.close()
    }
  }, [])

  return { modalRef, openModal, closeModal }
}
</code></pre>
<blockquote>
<p>･ openModal関数 ⇒ ボタン要素などに追加 ⇒ モーダルを開くことが可能
･ closeModal関数 ⇒ 同様、モーダルを閉じることが可能</p>
</blockquote>
<hr>
<h3>Hooks とは</h3>
<blockquote></blockquote>
<p>React Hooksは、関数コンポーネントで状態管理やライフサイクル機能などを使えるようにするための機能。HooksはReact 16.8で導入され、それ以前のクラスコンポーネントでしか使用できなかった多くの機能を関数コンポーネントでも利用できるようにしました。</p>
<ul>
<li><strong><code>useState</code>: コンポーネントの状態を管理</strong></li>
<li><strong><code>useEffect</code>: 副作用（データの取得、購読など）を扱う</strong></li>
<li><strong><code>useContext</code>: Reactのコンテキストを関数コンポーネントで利用</strong></li>
<li><strong><code>useRef</code>: DOM要素への参照や、レンダー間での値の保持を可能に</strong></li>
<li><strong><code>useCallback</code>: 関数をメモ化し、依存する値に変更があった場合にのみ関数を再生成</strong></li>
</ul>
<h3>Custom Hooks</h3>
<blockquote></blockquote>
<p>カスタムHooksは、これらの基本的なHooksを組み合わせて、特定の機能をカプセル化し、再利用可能なもの。<strong><code>useModal</code></strong> というカスタムHookは、モーダルダイアログの参照を作成し、そのダイアログを開閉する機能を提供している。</p>
<p>&lt;aside&gt;
📌 カリキュラムページでの説明</p>
<hr>
<h3><strong>useRef</strong></h3>
<p>useRefはReactコンポーネント内のDOMノードやその他のReact要素への参照を保持するために使用されます。</p>
<p>一般的にDOM要素の参照の際に利用され、DOM要素に直接アクセスして操作できます。</p>
<p>このコードではDialogの要素を参照して操作するために利用しています。</p>
<h3><strong>useCallback</strong></h3>
<p>コールバック関数をメモ化して、同じコールバック関数のインスタンスを再利用します。</p>
<p>メモ化とは、関数の実行結果をキャッシュしておくことで、同じ引数が与えられた場合に再計算をせずにキャッシュされた結果を返す手法です。</p>
<p>これにより、子コンポーネントが余分に再レンダリングされるのを防ぐため、パフォーマンスを向上のために利用されます。</p>
<p>&lt;/aside&gt;</p>
<p>まぁ、コードの詳しいことは省いて、そんな便利な機能があるんだぁ</p>
<p>くらいにとどめておこうっと。</p>
<hr>
<p>最後に、daisyUI のモーダルを反映させるために 以下のコマンドを実行した。</p>
<pre><code class="language-tsx">docker compose exec web yarn build:css
</code></pre>
<p><img src="https://prod-files-secure.s3.us-west-2.amazonaws.com/ccf942f5-0210-45f3-978d-34d2d60a8956/a9538434-cccc-4746-8aec-dfc1d411bdae/Untitled.png" alt="Untitled"></p>
<p>はい OK。</p>
<p>テストコード</p>
<pre><code class="language-tsx">docker compose exec web yarn jest
</code></pre>
<!-- notionvc: ccd59339-540d-40d0-bed6-800b2d351529 -->