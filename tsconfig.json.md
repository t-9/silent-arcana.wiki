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
