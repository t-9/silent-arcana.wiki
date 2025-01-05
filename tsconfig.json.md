 TypeScript をコンパイルするときのいろいろな設定をまとめるファイル

## compilerOptions
TypeScriptコンパイラへの指示書  
TypeScript のコードをコンパイル（変換）するときに、どんなルールやモードでやるのかをまとめて指示してあげる場所

### target
TypeScript をコンパイルした結果を、どの JavaScript バージョンに合わせるか選ぶための設定。  
古いブラウザもサポートしたいなら "es5"、最新の機能を使いたいなら "esnext" というふうに使い分ける。  
"esnext" は最新の JavaScript 機能を使うモードだから、将来も含めて新しい書き方を活かせる。

### module
生成される JavaScript のモジュール形式を指定する。
"esnext" にすると import や export がそのまま使える ES Modules になる。
今のモダンな開発ではこの形式が主流。  
ES ModulesはECMAScriptの標準仕様に準拠している。  
CommonJSはNode.js独自の仕組みだから、ブラウザではそのまま動かない場合が多い。  
ES Modulesならブラウザでも動くし、Node.jsでも設定次第で使える。  

### moduleResolution
TypeScript がモジュールを探すときのアルゴリズムを指定する設定。  
"node" にすると Node.js と同じ探し方になる。  
だから import ... from '...' のときに Node.js 風の方法でファイルを探してくれる。  
React や Node.js のプロジェクトでよく使われる設定。

### strict
型チェックをどの程度厳しくするかを一括で管理するフラグ。  
これを true にすると、TypeScript の「厳格モード」がオンになる。

### esModuleInterop
CommonJS（require）形式で書かれたライブラリを、ES Modules（import / export）形式で読み込みやすくしてくれる設定。  
true にすると、既存のライブラリとの相性がぐっと良くなる。  
これがあると import defaultExport from 'xxx' みたいに柔軟に扱えるようになる。  
便利だから、多くのプロジェクトで有効になっている。

### sourceMap
TypeScript から生成された JavaScript に対応する「ソースマップ」を出力するかどうかを決める。
true にするとデバッグ時に元の TypeScript の行数やコードを見られるから、とっても便利。  
たとえばブラウザの開発者ツールでエラー行を確認するときに、どの行でエラーが起きているかが一目でわかるようになる。

### outDir
コンパイル後の JavaScript ファイルをどのディレクトリに入れるかを指定する

### resolveJsonModule
これを true にすると、TypeScript のコードの中で .json ファイルを import することができるようになる。  
import data from './data.json' みたいな書き方が気軽にできて、Mock データや設定ファイルを直接読める。

### skipLibCheck
外部ライブラリの型定義ファイル (.d.ts) を細かくチェックしないようにして、ビルド速度を上げるオプション。

### noUnusedLocals
使っていない変数があるとエラーにして教えてくれるオプション。

### noUnusedParameters
使っていないパラメータがあるとエラーにして教えてくれるオプション。

### removeComments
コンパイル後のファイルからコメントを消すかどうか。  
本番にあげるファイルを少しでも軽くしたいときに使われる。

## include
コンパイルの対象にするファイルの場所

## exclude
コンパイルから外すフォルダ

## ts-node
TypeScript のファイルをコンパイルなしで実行できるツール

### esm
ES Modules をそのまま使えるようにする設定

### experimentalSpecifierResolution
"node"を指定すると、Node.js のモジュール解決を使う、実験的機能が有効になる。  
新しめの機能だから、環境に合わせて注意する必要がある。