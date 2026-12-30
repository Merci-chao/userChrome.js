**🌐 [English Version](README.md)**

---

💡🐞 ご提案やバグ報告は[こちら](https://github.com/Merci-chao/userChrome.js/discussions/new/choose)にどうぞ（日本語で OK）。スクリーン録画やスクリーンショットの添付を強く推奨。

---

# [Multi Tab Rows（多段タブ）](https://github.com/Merci-chao/userChrome.js/blob/main/MultiTabRows@Merci.chao.uc.js)
Firefox に多段タブ表示をサポートさせる。

![screenshot](https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/preview-jp.png)

## 紹介
注目ポイントは、スクリーンショットや詳しい説明とともに[紹介ページ](https://merci-chao.github.io/userChrome.js/multitabrows/ja)にまとめていますので、ぜひご覧ください。

## 互換性
- Firefox 161〜163、ESR（115、153）

- Windows、macOS、Ubuntu

- 一般的なスクリプトローダーに対応、例：
	- [onemen/firefox-scripts](https://onemen.github.io/firefox-scripts)
	- [MrOtherGuy/fx-autoconfig](https://github.com/MrOtherGuy/fx-autoconfig)
 	- [alice0775/userChrome.js](https://github.com/alice0775/userChrome.js)
 	- [BSTweaker/UserChromeJS](https://bitbucket.org/BSTweaker/userchromejs/src/master/loader/)
 	- [Endor8/userChrome.js](https://github.com/Endor8/userChrome.js)

## 注意事項
**🚨 ご使用の前に、以下の注意点をよくお読みください：**

- **非対応環境**

  このスクリプトは Windows 7〜11 向けに開発されており、macOS 27 と Ubuntu 26（Linux）で動作確認済み。その他の Firefox 派生ブラウザー、変更が頻繁な Nightly チャンネル、および ESR 以外の旧バージョンはサポート対象外。

- **競合の可能性**
  
  Firefox に最適化されたレイアウト計算を多く含むため、タブ関連の旧式拡張（例：Tab Mix Plus）、スクリプト（`*.uc.js`）、カスタマイズスタイル（`userChrome.css`）との競合によって、不具合が発生する可能性がある。
  <p>⚠️ 以下のインストール手順をよく読んで、慎重に進めてください。</p>

- **自己責任での利用**
  
  このスクリプトは非公式かつ複雑で、管理者は私一人のみ。予期しないバグが含まれる可能性があり、問題が発生した場合は Firefox を再起動する必要があるかもしれない。特に、旧バージョンのスクリプトを最新の Firefox で使用したとき、最悪の場合ブラウザーが使用不能になり、以前のセッションが永久に失われる可能性もある。そのような場合には、スクリプトの無効化が必要になることがある。これらのリスクに対応できる準備がある方のみご使用ください。

- **高度複雑・自作改変不向き**

  このスクリプトは単純な調整というより、綿密なタブ拡張に近い。一万以上の行に及ぶロジックとスタイルをひとつのファイルにまとめており、典型的なスクリプトと同じくらい扱いやすいままになっている。完璧さとパフォーマンスを意識した本格的な実装であり、開発では行数は気にする点ではない⸺Tab Mix Plus が中途半端な千行ほどだけで実現できることは決してないのと同じ。ただし、もしコードがシンプルで完全に理解しやすく、より強い安心感を与え、さらに自由に改修できるものを好むなら、これは好ましい選択にはならないかもしれない。

- **セキュリティ上の注意**

  信頼できるソースからのスクリプトやファイルのみを使用してください。悪意のあるコードは深刻な被害を引き起こす可能性があり、ファイルの破損、アカウントへの不正侵入、銀行やクレジットカードなどの個人情報の盗難につながる恐れがある。しかも、これらはまったく気づかないうちに発生することもある。

## インストール手順

<details>
	<summary>🚀 爆速ガイド（今北産業向け・3 行じゃないけど）</summary>
	<ol>
		<li>
			<p>以下を取り除く（心当たりがなければ無視）：</p>
			<ul>
				<li><code>userChrome.css</code>（競合の可能性高）</li>
				<li>
					<p>多段タブ用スクリプト・拡張機能</p>
					<details>
						<summary>例</summary>
						<p></p>
						<ul>
							<li>MultiRowTabLiteforFx.uc.js</li>
							<li>MultiRowTab-scrollable.uc.js</li>
							<li>MultiRowNew@Fu.uc.js</li>
							<li>TabMoveOnly.uc.js</li>
							<li>Tab Mix Plus</li>
						</ul>
					</details>
				</li>
			</ul>
		</li>
		<li>
			<p>userChrome.js を導入（導入済みならスキップ）；</p>
			<details>
				<summary>導入方法</summary>
				<ol>
					<li>
						<p>インストーラーをダウンロードし、Firefox を起動したまま実行：</p>
						<ul>
							<li>Windows ⸺ <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_win.exe"><code>installer_win.exe</code></a></li>
							<li>macOS ⸺ <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_mac"><code>installer_mac</code></a></li>
							<li>Linux ⸺ <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_linux"><code>installer_linux</code></a></li>
							<li>Linux ARM64 ⸺ <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_linux_aarch64"><code>installer_linux_aarch64</code></a></li>
						</ul>
					</li>
					<li>
						<p>Firefox で開いたタブで 2 項目を選択し、Install / Update をクリック：</p>
						<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/firefox-scripts-installer-no-restart.png">
					</li>
				</ol>
			</details>
		</li>
		<li>
			<p><a href="https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/MultiTabRows@Merci.chao.uc.js">スクリプト</a>を右クリックして保存し、<code>chrome</code> フォルダーに入れる；</p>
			<details>
				<summary><code>chrome</code> の場所</summary>
				<p></p>
				<ol>
					<li><p>アドレスバーに <code>about:support</code> と入力して <code>Enter</code> キーを押す；</li>
					<li><p>「プロファイルフォルダー」のところで「フォルダーを開く」をクリック；</p></li>
					<li><p>開いたフォルダー内に <code>chrome</code> フォルダーを作成。</p></li>
				</ol>
			</details>
		</li>
		<li>
			<p>Firefox を再起動して完了！</p>
		</li>
	</ol>
	<p>🛟 うまくいかない？下の詳細手順に従って、もう一度試してみてください。</p>
</details>
<details>
	<summary>📖 詳細手順（推奨）</summary>
	<ol>
		<li>
			<p>上記の<a href="#互換性">互換性リスト</a>に記載されている Firefox のバージョンを使用しているか確認してください。それ以外の Firefox バージョンや OS は、サポート対象外となる可能性がある。</p>
		</li>
		<li>
			<p>スクリプトローダー（userChrome.js）をインストールする。すでに使用している場合は、手順 3 に進む。使えるスクリプトローダーはいくつかある：</p>
			<ul>
				<li>
					<p><a href="https://onemen.github.io/firefox-scripts">onemen/firefox-scripts</a>（バイブコーディングで開発されたインストーラーとアップデーター搭載）</p>
					<p></p>
					<details>
						<summary>インストール手順（インストーラー）</summary>
						<p></p>
						<p>📝 これは簡易な参考用の手順なので、正確で詳細な情報は上記の公式ページ（英語）を確認してください。</p>
						<ol>
							<li>
								<p><a href="https://github.com/onemen/firefox-scripts/releases/tag/latest">公式ページ</a>か以下の直接リンクから OS 用インストーラーをダウンロード：</p>
								<ul>
									<li>Windows ⸺ <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_win.exe"><code>installer_win.exe</code></a></li>
									<li>macOS ⸺ <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_mac"><code>installer_mac</code></a></li>
									<li>Linux ⸺ <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_linux"><code>installer_linux</code></a></li>
									<li>Linux ARM64 ⸺ <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_linux_aarch64"><code>installer_linux_aarch64</code></a></li>
								</ul>
							</li>
							<li>
								<p>Firefox 起動中にインストーラーを実行。</p>
							</li>
							<li>
								<p>Firefox に表示されるインストールページで必要な要素をインストール（管理者権限が必要な場合あり）：</p>
								<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/firefox-scripts-installer.png">
							</li>
							<li>
								<p>導入が正しく動いているか確認：</p>
								<ul>
									<li>Firefox のアドレスバーに <code>chrome://firefox-scripts/content/ui/updater.html</code> を貼り付けて開く。</li>
									<li>ページが表示され、すべての項目が緑色の状態であることを確認。</li>
								</ul>
							</li>
							<li>
								<p>更新が公開されたら、Firefox に表示されるアップデーターページで要素を更新：</p>
								<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/firefox-scripts-updater.png">
							</li>
						</ol>
					</details>
					<details>
						<summary>インストール手順（手動）</summary>
						<p></p>
						<p>📝 これは簡易な参考用の手順なので、正確で詳細な情報は上記の公式ページ（英語）を確認してください。</p>
						<ol>
							<li>
								<p>導入に必要なファイルを<a href="https://github.com/onemen/firefox-scripts/releases/tag/latest">公式ページ</a>か以下の直接リンクから入手：</p>
								<ul>
									<li><a href="https://github.com/onemen/firefox-scripts/releases/latest/download/fx-folder.zip"><code>fx-folder.zip</code></a></li>
									<li><a href="https://github.com/onemen/firefox-scripts/releases/latest/download/utils.zip"><code>utils.zip</code></a></li>
								</ul>
							</li>
							<li>
								<p>アドレスバーに <code>about:support</code> と入力して <code>Enter</code> キーを押し、「トラブルシューティング情報」ページを開いて、プログラムフォルダーとプロファイルフォルダーを確認：</p>
								<ul>
									<li>
										<p>「プログラムの実行ファイル」のところでプログラムフォルダーを確認。例：</p>
										<ul>
											<li>Windows ⸺ <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS ⸺ <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux ⸺ <code>/opt/firefox</code> または <code>/usr/lib/firefox</code>（パスが <code>/snap/firefox</code> で始まる場合は、代わりに <code>/etc/firefox</code> を使用し、フォルダーが存在しなければ作成）</li>
										</ul>
									</li>
									<li>
										<p>「プロファイルフォルダー」のところで「フォルダーを開く」をクリック。</p>
									</li>
								</ul>
							</li>
							<li>
								<p>必要なファイルを正しいフォルダーに展開：</p>
								<ul>
									<li><code>fx-folder.zip</code> ファイルを開き、<code>fx-folder</code> フォルダーから <code>config.js</code> ファイルと <code>defaults</code> フォルダーをプログラムフォルダーに直接展開（管理者権限が必要な場合あり）。</li>
									<li>プロファイルフォルダーに <code>chrome</code> フォルダーがなければ作成。</li>
									<li><code>chrome</code> フォルダーに <code>utils</code> フォルダーがなければ作成。</li>
									<li><code>utils.zip</code> ファイルを開き、すべてのファイルを <code>utils</code> フォルダーに直接展開。</li>
								</ul>
							</li>
							<li>
								<p>about:support の右上にある「起動時キャッシュを消去...」ボタンをクリックして Firefox を再起動。</p>
							</li>
							<li>
								<p>導入が正しく動いているか確認：</p>
								<ul>
									<li>
										<p>アドレスバーに <code>about:config</code> と入力して <code>Enter</code> キーを押し、「高度な設定」ページを開いて、<code>extensions.firefox-scripts.lastScriptsCheckDate</code> を検索し、設定が存在することを確認。</p>
									</li>
								</ul>
							</li>
							<li>
								<p>更新が公開されたら、Firefox に表示されるアップデーターページで要素を更新：</p>
								<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/firefox-scripts-updater.png">
							</li>
						</ol>
					</details>
				</li>
				<li>
					<p><a href="https://github.com/MrOtherGuy/fx-autoconfig">MrOtherGuy/fx-autoconfig</a>（更新確認機能搭載）</p>
					<p></p>
					<details>
						<summary>インストール手順</summary>
						<p></p>
						<p>📝 これは簡易な参考用の手順なので、正確で詳細な情報は上記の公式ページ（英語）を確認してください。</p>
						<ol>
							<li>
								<p><code>fx-autoconfig-master.zip</code> ファイルを<a href="https://github.com/MrOtherGuy/fx-autoconfig/archive/refs/heads/master.zip">直接リンク</a>か<a href="https://github.com/MrOtherGuy/fx-autoconfig">公式ページ</a>から入手：</p>
								<ul>
									<li>緑の「Code」ボタンをクリック。</li>
									<li>「Download ZIP」を選ぶ。</li>
								</ul>
							</li>
							<li>
								<p>アドレスバーに <code>about:support</code> と入力して <code>Enter</code> キーを押し、「トラブルシューティング情報」ページを開いて、プログラムフォルダーとプロファイルフォルダーを確認：</p>
								<ul>
									<li>
										<p>「プログラムの実行ファイル」のところでプログラムフォルダーを確認。例：</p>
										<ul>
											<li>Windows ⸺ <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS ⸺ <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux ⸺ <code>/opt/firefox</code> または <code>/usr/lib/firefox</code>（パスが <code>/snap/firefox</code> で始まる場合は、代わりに <code>/etc/firefox</code> を使用し、フォルダーが存在しなければ作成）</li>
										</ul>
									</li>
									<li>
										<p>「プロファイルフォルダー」のところで「フォルダーを開く」をクリック。</p>
									</li>
								</ul>
							</li>
							<li>
								<p><code>fx-autoconfig-master.zip</code> ファイルを展開して、内容を正しいフォルダーに置く：</p>
								<ul>
									<li><code>fx-autoconfig-master\program</code> フォルダーから <code>config.js</code> ファイルと <code>defaults</code> フォルダーをプログラムフォルダーに置く（管理者権限が必要な場合あり）。</li>
									<li><code>fx-autoconfig-master\profile</code> フォルダーから <code>chrome</code> フォルダーをプロファイルフォルダーに置く。</li>
								</ul>
							</li>
							<li>
								<p>すでにスクリプトを使っている場合：</p>
								<ul>
									<li>選択肢 A：<code>chrome</code> フォルダーの <code>*.uc.js</code> ファイルを全部 <code>chrome\JS</code> サブフォルダーに移動。</li>
									<li>選択肢 B：<code>chrome\utils\chrome.manifest</code> ファイルを編集して <code>content userscripts <mark>../JS/</mark></code> を <code>content userscripts <mark>../</mark></code> に変更。これで <code>chrome</code> フォルダーから直接読み込む。</li>
								</ul>
							</li>
							<li>
								<p>about:support の右上にある「起動時キャッシュを消去...」ボタンをクリックして Firefox を再起動。</p>
							</li>
							<li>
								<p>導入が正しく動いているか確認：</p>
								<ul>
									<li>ツールメニュー（<code>Alt</code>+<code>T</code>）に userScripts という新しいメニュー項目が追加されているかチェック。</li>
								</ul>
							</li>
							<li>
								<p>さらに、自動更新確認機能を有効：</p>
								<ul>
									<li>アドレスバーに <code>about:config</code> と入力して <code>Enter</code> キーを押し、「高度な設定」ページを開いて、検索ボックスに <code>userChromeJS.updates.update-check.enabled</code> を貼り付けて追加ボタン（✚）をクリックし、値を真偽値で <code>true</code> に設定して作成。</li>
								</ul>
							</li>
						</ol>
					</details>
				</li>
				<li>
					<p><a href="https://github.com/alice0775/userChrome.js">alice0775/userChrome.js</a></p>
					<p></p>
					<details>
						<summary>インストール手順</summary>
						<p></p>
						<p>📝 これは簡易な参考用の手順なので、正確で詳細な情報は上記の公式ページを確認してください。</p>
						<ol>
							<li>
								<p>アドレスバーに <code>about:support</code> と入力して <code>Enter</code> キーを押し、「トラブルシューティング情報」ページを開いて、プログラムフォルダーとプロファイルフォルダーを確認：</p>
								<ul>
									<li>
										<p>「プログラムの実行ファイル」のところでプログラムフォルダーを確認。例：</p>
										<ul>
											<li>Windows ⸺ <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS ⸺ <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux ⸺ <code>/opt/firefox</code> または <code>/usr/lib/firefox</code>（パスが <code>/snap/firefox</code> で始まる場合は、代わりに <code>/etc/firefox</code> を使用し、フォルダーが存在しなければ作成）</li>
										</ul>
									</li>
									<li>
										<p>「プロファイルフォルダー」のところで「フォルダーを開く」をクリック。</p>
									</li>
								</ul>
							</li>
							<li>
								<p><a href="https://github.com/alice0775/userChrome.js">公式ページ</a>を開き、緑の Code ボタンの左にある Go to file 検索ボックスを探すか、<code>T</code> キーを押してフォーカス：</p>
								<ul>
									<li><code>userChrome.js</code> と入力して最新バージョン（通常は <code>xxx/userChrome.js</code>）を選び、ダウンロードボタンをクリックして保存。<br><img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/github-download-file.png"></li>
									<li><code>install_folder</code> と入力して最新バージョン（通常は <code>xxx/install_folder</code>）を選び、<code>config.js</code> ファイルと <code>defaults/pref/config-prefs.js</code> ファイルをダウンロード。</li>
								</ul>
								<p>⚠️ コピーして貼り付けやその他の方法で作成すると、誤ったファイルエンコードが発生する可能性がある。</p>
							</li>
							<li>
								<p>必要なファイルをプログラムフォルダーに配置：</p>
								<ul>
									<li><code>config.js</code> ファイルをプログラムフォルダーに置く（管理者権限が必要な場合あり）。</li>
									<li><code>config-prefs.js</code> ファイルをプログラムフォルダー内の <code>defaults\pref</code> サブフォルダーに置く。</li>
								</ul>
							</li>
							<li>
								<p>必要なファイルをプロファイルフォルダーに配置：</p>
								<ul>
									<li>プロファイルフォルダーに <code>chrome</code> フォルダーが存在しなければ作成。</li>
									<li><code>userChrome.js</code> ファイルを <code>chrome</code> フォルダーに置く。</li>
								</ul>
							</li>
							<li>
								<p>about:support の右上にある「起動時キャッシュを消去...」ボタンをクリックして Firefox を再起動。</p>
							</li>
							<li>
								<p>導入が正しく動いているか確認：</p>
								<ul>
									<li>
										<p><code>Ctrl</code>+<code>Shift</code>+<code>J</code> を押して「ブラウザーコンソール」を開き、「ログ」と「ブラウザー」フィルターを有効にして「出力を絞り込み」に <code>getScripts</code> を入力し、関連ログが表示されるか確認。</p>
										<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/alice-scriptloader-ja.png">
									</li>
								</ul>
							</li>
						</ol>
					</details>
				</li>
				<li>
					<p><a href="https://bitbucket.org/BSTweaker/userchromejs/src/master/loader/">BSTweaker/UserChromeJS</a></p>
					<p></p>
					<details>
						<summary>インストール手順</summary>
						<p></p>
						<p>📝 これは簡易な参考用の手順なので、正確で詳細な情報は上記の公式ページを確認してください。</p>
						<ol>
							<li>
								<p>アドレスバーに <code>about:support</code> と入力して <code>Enter</code> キーを押し、「トラブルシューティング情報」ページを開いて、プログラムフォルダーとプロファイルフォルダーを確認：</p>
								<ul>
									<li>
										<p>「プログラムの実行ファイル」のところでプログラムフォルダーを確認。例：</p>
										<ul>
											<li>Windows ⸺ <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS ⸺ <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux ⸺ <code>/opt/firefox</code> または <code>/usr/lib/firefox</code>（パスが <code>/snap/firefox</code> で始まる場合は、代わりに <code>/etc/firefox</code> を使用し、フォルダーが存在しなければ作成）</li>
										</ul>
									</li>
									<li>
										<p>「プロファイルフォルダー」のところで「フォルダーを開く」をクリック。</p>
									</li>
								</ul>
							</li>
							<li>
								<p>必要なファイルを準備：</p>
								<ul>
									<li>
										<p><a href="https://bitbucket.org/BSTweaker/userchromejs/src/master/loader/">公式ページ</a>を開き、表示されているソースコードをコピーして <code>config.js</code> という名前で保存（UTF-8 BOM なしで保存）。</p>
										<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/BSTweaker-config-js.png">
									</li>
									<li>
										<p><code>config-prefs.js</code> という名前のファイルを作成し、以下の内容を記述（UTF-8 BOM なしで保存）：</p>
										<pre>pref("general.config.obscure_value", 0);<br>pref("general.config.filename", "config.js");<br>pref("general.config.sandbox_enabled", false);</pre>
									</li>
									<li>
										<p><a href="https://bitbucket.org/BSTweaker/userchromejs/src/master/loader/UserChromeJSLoader.mjs"><code>UserChromeJSLoader.mjs</code></a> ファイルをダウンロード：</p>
										<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/BSTweaker-save-file.ja.png">
									</li>
								</ul>
							</li>
							<li>
								<p>必要なファイルをプログラムフォルダーに配置：</p>
								<ul>
									<li><code>config.js</code> ファイルをプログラムフォルダーに置く（管理者権限が必要な場合あり）。</li>
									<li><code>config-prefs.js</code> ファイルをプログラムフォルダー内の <code>defaults\pref</code> サブフォルダーに置く。</li>
								</ul>
							</li>
							<li>
								<p>必要なファイルをプロファイルフォルダーに配置：</p>
								<ul>
									<li>プロファイルフォルダーに <code>chrome</code> フォルダーがなければ作成。</li>
									<li><code>UserChromeJSLoader.mjs</code> ファイルを <code>chrome</code> フォルダーに置く。</li>
								</ul>
							</li>
							<li>
								<p>about:support の右上にある「起動時キャッシュを消去...」ボタンをクリックして Firefox を再起動。</p>
							</li>
							<li>
								<p>導入が正しく動いているか確認：</p>
								<ul>
									<li>ツールメニュー（<code>Alt</code>+<code>T</code>）に UserChromeJSLoader という新しいメニュー項目が追加されていることを確認。</li>
								</ul>
							</li>
						</ol>
					</details>
				</li>
				<li>
					<p><a href="https://github.com/Endor8/userChrome.js">Endor8/userChrome.js</a></p>
					<p></p>
					<details>
						<summary>インストール手順</summary>
						<p></p>
						<p>📝 これは簡易な参考用の手順なので、正確で詳細な情報は上記の公式ページ（ドイツ語）を確認してください。</p>
						<ol>
							<li>
								<p><code>Firefox-anpassungen.zip</code> ファイルを<a href="https://raw.githubusercontent.com/Endor8/userChrome.js/master/userChrome/Dateien/Firefox-anpassungen.zip">直接リンク</a>か<a href="https://github.com/Endor8/userChrome.js/tree/master/userChrome">公式ページ</a>から入手：</p>
							</li>
							<li>
								<p>アドレスバーに <code>about:support</code> と入力して <code>Enter</code> キーを押し、「トラブルシューティング情報」ページを開いて、プログラムフォルダーとプロファイルフォルダーを確認：</p>
								<ul>
									<li>
										<p>「プログラムの実行ファイル」のところでプログラムフォルダーを確認。例：</p>
										<ul>
											<li>Windows ⸺ <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS ⸺ <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux ⸺ <code>/opt/firefox</code> または <code>/usr/lib/firefox</code>（パスが <code>/snap/firefox</code> で始まる場合は、代わりに <code>/etc/firefox</code> を使用し、フォルダーが存在しなければ作成）</li>
										</ul>
									</li>
									<li>
										<p>「プロファイルフォルダー」のところで「フォルダーを開く」をクリック。</p>
									</li>
								</ul>
							</li>
							<li>
								<p><code>Firefox-anpassungen.zip</code> ファイルを展開して、内容を正しいフォルダーに置く：</p>
								<ul>
									<li><code>userChromeJS</code> フォルダーと <code>config.js</code> ファイルをプログラムフォルダーに置く（管理者権限が必要な場合あり）。</li>
									<li><code>config-prefs.js</code> ファイルをプログラムフォルダー内の <code>defaults\pref</code> サブフォルダーに置く。</li>
									<li><code>chrome</code> フォルダーをプロファイルフォルダーに置く。</li>
								</ul>
							</li>
							<li>
								<p>about:support の右上にある「起動時キャッシュを消去...」ボタンをクリックして Firefox を再起動。</p>
							</li>
						</ol>
					</details>
				</li>
			</ul>
			<p>どのローダーを使っても、このスクリプトを適用する上で実質的な違いはない。好きなものを選べばいい。</p>
			<p>🚨 Firefox のアップデート後にスクリプトローダーが動作しなくなるのは非常によくあるケース。その場合は、使用しているスクリプトローダーの新しいバージョンを上記のページで確認してください。</p>
		</li>
		<li>
			<p>他のタブ関連スクリプトやカスタマイズスタイルが有効になっていないことを確認してください。念のため、他の <code>*.uc.js</code> と <code>userChrome.css</code> ファイルを一時的に <code>chrome</code> フォルダーから移動する。</p>
			<p>🚨 <code>userChrome.css</code> のカスタマイズスタイルとの競合による問題が多数報告されており、まずタブやタブバーに関連するすべてのスタイルを削除し、以下の設定でカバーできない場合は、必要に応じて後から書き直すことを強く推奨。</p>
			<p>📝 使用する OS の設定によっては、ファイル拡張子が既定で非表示になっている場合がある。例えば、<code>*.uc.js</code> や <code>userChrome.css</code> は <code>*.uc</code> や <code>userChrome</code> とのみ表示される。ファイルを右クリックして「プロパティ」を選択することで、ファイルの種類と拡張子を確認できる。</p>
		</li>
		<li>
			<p>📥 <a href="https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/MultiTabRows@Merci.chao.uc.js">スクリプトファイル</a>をダウンロードし（右クリックして保存）、<code>chrome</code> フォルダーに配置する（MrOtherGuy/fx-autoconfig 使用時は <code>chrome\JS</code> サブフォルダー）。</p>
			<p>⚠️ コピーして貼り付けやその他の方法で作成すると、誤ったファイルエンコードが発生する可能性がある。</p>
			<p>⛔ 保存中または保存後にファイル名を変更しないでください。</p>
		</li>
		<li>
			<p>Firefox を再起動して適用する。</p>
		</li>
		<li>
			<p>手順 3 で一部のファイルを <code>chrome</code> フォルダーの外に移動した場合は、まずこのスクリプトが正常に動作することを確認してください。動作が確認できたら、ファイルを戻してください。もし競合が発生した場合は、そのスクリプトや <code>userChrome.css</code> 内のルールを調整してください。お困りの際は、🛟 <a href="https://github.com/Merci-chao/userChrome.js/discussions/new?category=q-a">こちら</a>に情報をご提供ください（日本語で OK）。</p>
		</li>
	</ol>
</details>

## 設定
[about:config](https://support.mozilla.org/kb/about-config-editor-firefox) を開いて、`userChromeJS.multiTabRows@Merci.chao.` で始まる設定項目を検索してください。グレー表示の項目は他の設定との関係で無効化されている。

<details>
	<summary><code>user.js</code> による設定（非推奨）</summary>
	<p></p>
	<p>接頭辞 <code>userChromeJS.multiTabRows@Merci.chao.</code> を含めてください。例：</p>

```js
user_pref("userChromeJS.multiTabRows@Merci.chao.maxTabRows", 5);
```

<p>⚠️ 他の設定との依存関係により、これらの設定の多くが反映されない可能性がある。<code>user.js</code> を使用するのではなく、about:config 経由で直接設定することを強く推奨。</p>
</details>

### 操作

| 項目（接頭辞あり） | 説明 |
| ------------- | ------------- |
| `animateTabMoveShiftKeyToPause` | <p>🔸 **Shift キーでドラッグアニメ一時停止**</p><p>`Shift` キーを押している間、ドラッグ＆ドロップのアニメーションを一時停止して代わりにドロップインジケーターを表示し、他の段の特定アイテムの隣に移動しづらい特別な状況で役立つ。</p> |
| `animateTabMoveUnderLimit` | <p>🔸 **タブ数上限でドラッグアニメ停止**</p><p>表示されているタブ数がこの値に達すると、ドラッグ＆ドロップのアニメーションを無効化し、代わりにドロップインジケーターを表示する。多くのタブでドラッグ操作が重くなる場合は、この値を下げることを検討。もし常にインジケーターを使ってタブを移動したいのであれば、値を `3` 未満に設定することでインジケーターモードを強制的に有効化できる。</p> |
| `animationDuration` | <p>🔸 **アニメーション時間**</p><p>アニメーションの時間（ミリ秒）、値は `0`～`1000`。`0` に設定すると、タブに関連するすべてのアニメーションが無効になる。</p><p>📝 長すぎるとパフォーマンスに影響する可能性がある。</p><p>📝 Firefox または OS の設定により、アニメーションが無効化されている可能性がある。[`ui.prefersReducedMotion`](#reducedMotion) を参照。</p> |
| `dragStackPreceding` | <p>🔸 **ドラッグ時に前タブもスタック**</p><p>ドラッグしたタブの前の選択したタブをスタックする（[`browser.tabs.dragDrop.multiselectStacking`](#multiselectStacking) を参照）。選択したタブの中央をドラッグすると、後続のタブが意図せず前に移動してしまう問題が発生するため、この設定を無効にすることで回避可能。</p> |
| `dragToGroupHighlight` | <p>🔸 **ドラッグ中グループ化強調**</p><p>グループ化される際にドラッグ中のタブを強調表示。Firefox 115 と 153 では非対応。</p> |
| `dynamicMoveOverThreshold` | <p>🔸 **ドラッグ動作を滑らかに**</p><p>ピン留めやグループ化されたタブのドラッグ時の移動を滑らかにする。Firefox 115 または `browser.tabs.dragDrop.createGroup.enabled` が無効な場合は非対応。</p> |
| `hideDragPreview` | <p>🔸 **ドラッグプレビューを非表示**</p><p>ドラッグ中にカーソルの傍に表示されるドラッグプレビューを非表示：</p><ul><li>`0`－常に表示</li><li>`1`－グループのみ</li><li>`2`－タブのみ</li><li>`3`－両方</li></ul> |
| `hidePinnedDropIndicator` | <p id="hidePinnedDropIndicator">🔸 **ピン留めインジケーター非表示**</p><p>ピン留めされたタブが存在しない場合に、タブをドラッグしてピン留めに変換する際に表示されるインジケーターを非表示。Firefox 115 では非対応。</p> |
| `hideScrollButtonsWhenDragging` | <p>🔸 **ドラッグ中スクロールボタン非表示**</p><p>ドラッグ中にスクロールボタンを視覚的に非表示。</p> |
| `linesToDragScroll` | <p>🔸 **ドラッグでスクロール段数**</p><p>タブを上端・下端へドラッグしたときのスクロール段数。最小値：`1`。</p> |
| `linesToScroll` | <p>🔸 **ホイールスクロール段数**</p><p>マウスホイール操作によるスクロール段数。最小値：`1`。</p> |
| `previewPanelNoteEditable` | <p>🔸 **プレビュー内ノート編集**</p><p>Firefox のタブノート機能が有効になっている場合、タブプレビューパネルにカーソルを合わせると、内部のノートを編集可能。Firefox 115 と 160 以降では非対応。</p> |
| `previewPanelShifted` | <p>🔸 **プレビューパネルをシフト**</p><p>多段がある場合にプレビューパネルをシフトし、下の段の項目が使いにくくなる影響を軽減。`previewPanelNoteEditable` が `true` の場合のみタブに影響。Firefox 115 では非対応。</p><ul><li>`0`－無効</li><li>`1`－グループ用</li><li>`2`－タブ用</li><li>`3`－両方用</li></ul> |
| `previewPanelShiftedAlways` | <p>🔸 **常時プレビューパネルをシフト**</p><p>一段しかない場合でもプレビューパネルをシフト。</p> |
| `scrollButtonsSize` | <p>🔸 **スクロールボタンの高さ**</p><p>ドラッグ中のスクロールボタンの高さ（ピクセル単位）。最小値：`0` だが、表示上は少なくとも 2 デバイスピクセルの高さになる。最大値はタブの高さの半分までに制限される。</p> |

### タブバーレイアウト

| 項目（接頭辞あり） | 説明 |
| ------------- | ------------- |
| `autoCollapse` | <p>🔸 **自動折りたたみ**</p><p>ホバーしていない時は、一段に折りたたむ。有効化すると、`tabsUnderControlButtons` と `positionPinnedTabs` は強制的に無効化される。Firefox 115 では `layout.css.has-selector.enabled` を `true` にする必要がある。</p><p>🧪 実験的な機能。</p> |
| `autoCollapseDelayCollapsing` | <p>🔸 **折りたたみまでの遅延**</p><p>カーソルが離れてから折りたたむまでの遅延（ミリ秒）。最小値：`0`。</p> |
| `autoCollapseDelayExpanding` | <p>🔸 **展開までの遅延**</p><p>ホバー後に展開されるまでの遅延（ミリ秒）。最小値：`0`。</p> |
| `compactControlButtons` | <p>🔸 **操作ボタンをコンパクト表示**</p><p>ウィンドウ操作ボタンをコンパクトに表示。Windows 7 および 8、またはタイトルバーが表示されている場合は利用不可。メニューバーが表示されているとき、ウェブアプリのみに影響。</p> |
| `controlButtonsAutoHide` | <p>🔸 **操作ボタンを自動非表示**</p><p>ウィンドウ操作ボタンを非表示にし、カーソルが上部の角に入るか、または上部の角からウィンドウ外へ出た際に表示：</p><ul><li>`0`－無効</li><li>`1`－最大化ウィンドウのみ</li><li>`2`－すべてのウィンドウ</li></ul><p>Windows 7 および 8、またはタイトルバーが表示されている場合は利用不可。メニューバーが表示されているとき、ウェブアプリのみに影響。</p> |
| `controlButtonsAutoHideOnTriggerExit` | <p>🔸 **トリガー離脱時非表示**</p><p>最大化ウィンドウにおいて、カーソルがトリガー領域から離れると操作ボタンが非表示になり、`false` に設定されている場合はカーソルがボタンから完全に離れた時のみ非表示になる。Firefox 115 では非対応。</p> |
| `controlButtonsAutoHideTriggerHeight` | <p>🔸 **操作ボタン表示のトリガー高さ**</p><p>操作ボタンの表示トリガー領域の高さ。</p> |
| `hamburgerMenuOnTabBar` | <p>🔸 **スマートウィンドウ時のタブバー上メニューボタン**</p><p>`false` に設定すると、スマートウィンドウ使用時に Firefox のメニューボタン（☰）がナビゲーションツールバーに戻される。`tabsAtBottom` が有効な場合は強制的に無効化される。Firefox 115 と 162 以降では非対応。</p> |
| `hideAllTabs` | <p>🔸 **タブ一覧ボタンを非表示**</p><p>「タブの一覧を表示」ボタンを非表示。Firefox 115 のみ対応。新バージョンの Firefox では、ボタンを右クリックして「ツールバーから削除」で非表示。</p> |
| `hideEmptyPlaceholderWhenScrolling` | <p>🔸 **スクロール時の空白な浮動領域を非表示**</p><p>左上に何もない場合、タブバーがスクロール可能時にその空白な浮動領域を非表示。`tabsUnderControlButtons` が `2` のときのみ有効。</p> |
| `justifyCenter` | <p>🔸 **タブを中央揃え**</p><p>タブを水平方向に中央揃えする設定：</p><ul><li>`0`－無効</li><li>`1`－一段のみの場合</li><li>`2`－常に有効（タブの閉じ方やグループの折りたたみ動作が若干異なる場合がある）</li></ul> |
| `maxTabRows` | <p>🔸 **表示可能な最大段数**</p><p>表示可能な最大段数。最小値：`1`。</p><p>📝 実際のカウントはウィンドウの幅によって変わり、`rowIncreaseEvery` を参照。</p> |
| `newTabButtonAfterLastTab` | <p>🔸 **最後のタブ後に新規タブボタン**</p><p>「新しいタブ」ボタンを最後のタブの後に配置。無効化されている場合、ツールバーのカスタマイズで指定された位置に従う。</p><p>📝 タブの直後に置かれた場合のみ最後のタブの後に固定される。</p> |
| `positionPinnedTabs` | <p>🔸 **ピン留めタブ固定位置**</p><p>タブバーがスクロール可能な時、ピン留めされたタブを通常タブの前にグリッドとして配置。</p> |
| `privateBrowsingIconOnNavBar` | <p>🔸 **プライベートアイコンをナビバーへ移動**</p><p>プライベートウィンドウアイコンをナビゲーションツールバーに移動。Firefox 115 では非対応。`tabsAtBottom` が有効な場合は強制的に有効化される。</p> |
| `rowIncreaseEvery` | <p>🔸 **幅ごとに段を追加**</p><p>ウィンドウ幅が広がるたびに表示可能な段数が 1 ずつ増える。幅が狭いウィンドウでは、同時に表示可能な段数が少なくなる。最小値 `0` に設定すると、最大段数が常に表示可能になる。</p> |
| `rowStartIncreaseFrom` | <p>🔸 **段増加開始の幅**</p><p>ウィンドウ幅がこの値＋`rowIncreaseEvery` より大きくなったとき、多段表示が可能になる。</p> |
| `smartWindowButtonOnNavBar` | <p>🔸 **スマートウィンドウ切替ボタンをナビバーへ移動**</p><p>クラシックウィンドウ上で、Firefox スマートウィンドウ切り替えボタンをナビゲーションツールバーに移動。`tabsAtBottom` が有効な場合は強制的に有効化される。Firefox 149 から 153 で利用可能。Firefox 154 以降では、カスタマイズツールバーを使ってボタンを直接移動。</p> |
| `spaceAfterTabs` | <p>🔸 **右上スペース**</p><p>ウィンドウ操作ボタンの前にある空白スペース。最小値：`0`。タイトルバーが非表示のとき利用可能。メニューバーが表示されているとき、ウェブアプリのみに影響。</p><p>📝 Firefox はバージョン 155 から、タブバーの右端に「伸縮自在のスペース」という空白を既定で追加するようになった。もしこの空白がいらないなら、ツールバーで右クリックしてカスタマイズモードに入り、その空白を削除してください。</p> |
| `spaceAfterTabsOnMaximizedWindow` | <p>🔸 **最大化時の右上スペース**</p><p>最大化時のウィンドウ操作ボタン前の空白スペース。最小値：`0`。タイトルバーが非表示のとき利用可能。メニューバーが表示されているとき、ウェブアプリのみに影響。</p> |
| `spaceBeforeTabs` | <p>🔸 **左上スペース**</p><p>ウィンドウの左上隅の空白スペース。最小値：`0`。タイトルバーが非表示のとき利用可能。メニューバーが表示されているとき、ウェブアプリのみに影響。</p> |
| `spaceBeforeTabsOnMaximizedWindow` | <p>🔸 **最大化時の左上スペース**</p><p>最大化時のウィンドウの左上隅の空白スペース。最小値：`0`。タイトルバーが非表示のとき利用可能。メニューバーが表示されているとき、ウェブアプリのみに影響。</p> |
| `tabsAtBottom` | <p>🔸 **タブバーの表示位置**</p><p>タブバーの位置を変更：</p><ul><li>`0`－メニューバー下</li><li>`1`－ナビゲーションツールバー下</li><li>`2`－ブックマークツールバー下</li><li>`-1`－ブラウザコンテンツ下</li></ul><p>Firefox 115 では非対応。</p><p>📝 Firefox はバージョン 155 から、タブバーの右端に「伸縮自在のスペース」という空白を既定で追加するようになった。もしこの空白がいらないなら、ツールバーで右クリックしてカスタマイズモードに入り、その空白を削除してください。</p> |
| `tabsbarItemsAlign` | <p>🔸 **タブバー項目の縦位置**</p><p>多段モードでタブバー内の項目（主にボタン）の配置：</p><ul><li>`start`－上</li><li>`center`－中</li><li>`end`－下</li></ul>`tabsUnderControlButtons` が `0` または `1` でタブバーがスクロール可能時のみ有効。 |
| `tabsUnderControlButtons` | <p>🔸 **タブバー全幅使用**</p><p>2 段目からタブバー全体の幅を使用：</p><ul><li>`0`－無効</li><li>`1`－タブバーがスクロール不可能時のみ（旧式オプション、非推奨）</li><li>`2`－常に有効</li></ul> |
| `thinScrollbar` | <p>🔸 **細いスクロールバー**</p><p>タブバーがスクロール可能な時、上下ボタンなしの細いスクロールバーを使用。</p> |

### タブサイズ

📝 既定値より狭く設定するのは推奨されない。Firefox は既定のオプション以上にコンパクトに動作するよう設計されていないため、予期しない不具合が起こる可能性がある。これらの設定は `userChrome.css` のルールで上書きされ、効果がなくなる場合がある。

| 項目（接頭辞あり） | 説明 |
| ------------- | ------------- |
| `gapAfterPinned` | <p>🔸 **ピン留めタブと通常タブの間隔**</p><p>最小値：`0`。</p> |
| `lastRowTabsFlexible` | <p>🔸 **最後の段のタブ幅伸縮**</p><p>多段がある場合、最後の段のタブ幅を伸縮自在にする。`justifyCenter` が `2` の場合は強制的に有効化される。</p> |
| `pinnedTabsFlexWidth` | <p>🔸 **ピン留めタブを通常幅扱い**</p><p>ピン留めされたタブのサイズを通常のタブと同様に扱う。有効化すると、`positionPinnedTabs` は強制的に無効化される。</p> |
| `pinnedTabsFlexWidthIndicator` | <p>🔸 **ピン留めタブ背景**</p><p>`pinnedTabsFlexWidth` が有効の場合、ピン留めされたタブ上に淡い背景を表示。</p> |
| `tabCornerRadius` | <p>🔸 **タブ角丸半径**</p><p>`-1` に設定すると既定値が適用される。</p> |
| `tabContentHeight` | <p>🔸 **タブ内容部分の高さ**</p><p>最小値：`16`。</p> |
| `tabContentHeightCompact` | <p>🔸 **自動コンパクトでの高さ**</p><p>Firefox 154 以降で自動ウィンドウ密度を選択した際のコンパクトモードのサイズ。値は通常モードの値に制限される。</p> |
| `tabHorizontalMargin` | <p>🔸 **タブ外側の水平余白**</p><p>最小値：`0`。</p> |
| `tabHorizontalPadding` | <p>🔸 **タブ内側の水平余白**</p><p>最小値：`0`。</p> |
| `tabHorizontalPaddingCompact` | <p>🔸 **自動コンパクトでの水平余白**</p><p>Firefox 154 以降で自動ウィンドウ密度を選択した際のコンパクトモードのサイズ。値は通常モードの値に制限される。</p> |
| `tabMaxWidth` | <p>🔸 **タブ最大幅**</p><p>タブの最大幅（周囲の余白を含む）。最小幅には `browser.tabs.tabMinWidth` を使用し、実際の最大幅は必ずこの値より小さくなることはない。</p> |
| `tabVerticalMargin` | <p>🔸 **タブ外側の垂直余白**</p><p>最小値：`0`。</p> |
| `tabVerticalMarginCompact` | <p>🔸 **自動コンパクトでの垂直余白**</p><p>Firefox 154 以降で自動ウィンドウ密度を選択した際のコンパクトモードのサイズ。値は通常モードの値に制限される。</p> |

### 外観

| 項目（接頭辞あり） | 説明 |
| ------------- | ------------- |
| `floatingBackdropBlurriness` | <p>🔸 **浮動領域の背景ぼかし強度**</p><p>タブバーがスクロール可能時に浮動領域の背景ぼかし強度を設定する。`tabsUnderControlButtons` が `2` のときのみ有効。Firefox 115 では、またはぼかし効果が効かない場合には非対応。</p> |
| `floatingBackdropClip` | <p>🔸 **浮動領域の後ろ側を切り取る**</p><p>タブバーがスクロール可能時に、浮動領域が覆う部分をクリップする。`tabsUnderControlButtons` が `2` のときのみ有効。</p> |
| `floatingBackdropOpacity` | <p>🔸 **浮動領域の背景不透明度**</p><p>タブバーがスクロール可能時に浮動領域の背景の不透明度を設定する。`tabsUnderControlButtons` が `2` かつ `floatingBackdropClip` が `false` のとき有効。値は `0`〜`100`。</p> |
| `nativeWindowStyle` | <p>🔸 **ネイティブスタイル表示**</p><p>背景を削除し、ウィンドウのネイティブなシステムスタイルを表示。例えば、Windows 11 の透明効果や [DWMBlurGlass](https://github.com/Maplespe/DWMBlurGlass) などのツールによる視覚効果。Windows 11 で完全な視覚効果を得るには、`widget.windows.mica` を有効にする必要がある場合がある。Windows 10 で DWM ツールを使用していない場合、この設定は `browser.theme.windows.accent-color-in-tabs.enabled` と似た動作をする。また、透過パターンでデザインされたテーマの背景色を除去可能。</p><p>📝 Windows 7 と 8 でテーマを使用している場合、この設定を有効にすると、ウィンドウの操作ボタンがテーマの背景画像に覆われる可能性がある。</p> |
| `scrollbarThumbColor` | <p>🔸 **スクロールバーつまみ色**</p><p>スクロールバーのつまみ部分の色。CSS カラー、変数、`auto` キーワードのいずれか。</p> |
| `scrollbarTrackColor` | <p>🔸 **スクロールバー軌道色**</p><p>スクロールバーの軌道部分の色。CSS カラー、変数、`auto` キーワードのいずれか。</p> |
| `showScrollShadow` | <p>🔸 **スクロール端のシャドウ表示**</p><p>タブバーがスクロール可能な場合、上下の端にシャドウを表示。</p> |
| `themeGradientOpacity` | <p>🔸 **テーマグラデーションの不透明度**</p><p>テーマのグラデーション画像の不透明度。値は `0`〜`100`。元の画像に透明度が含まれている場合、この設定を変更しても不透明度を高めることはできない。ツールバー領域にグラデーション画像を適用するテーマを使用している場合にのみ利用可能（例：Firefox 155+ 用 Firefox のテーマ）。</p> |
| `themeImageSize` | <p>🔸 **テーマ背景画像サイズ**</p><p>背景画像付きのテーマを使用する場合、その画像のサイズは以下に基づいて決定される：</p><ul><li>`-1`－画像の元のサイズ</li><li>`0`－許可されている最大段数</li><li>`1`－現在のウィンドウ幅で許可されている最大段数</li><li>`2`－現在の段数</li></ul><p>最適な選択は好みとテーマのデザインに依存。画像の高さが段数を収容できるほど十分に大きい場合は、違いはない。</p> |
| `toolbarColorOpacity` | <p>🔸 **ツールバー背景色の不透明度**</p><p>ツールバーの背景色と、ナビゲーションツールバーとタブバーの間にある区切り線の不透明度。値は `0`〜`100`。元の色に透明度が含まれている場合、この設定を変更しても不透明度を高めることはできない。</p> |
| `urlBarColorOpacity` | <p>🔸 **アドレスバー背景色の不透明度**</p><p>アドレスバーと検索バーの背景色の不透明度。値は `0`〜`100`。元の色に透明度が含まれている場合、この設定を変更しても不透明度を高めることはできない。</p> |

### その他

| 項目（接頭辞あり） | 説明 |
| ------------- | ------------- |
| `checkUpdate` | <p>🔸 **更新チェック**</p><p>Firefox 起動時や新しいウィンドウを開くたびにスクリプトの新バージョンを確認。`1` で有効化、`0` で無効化。値は最後に確認した時刻（例：`1793203200`）で更新される。`1` にリセットすると、新しいウィンドウで即時チェックが実行される。</p><p>💡 有効化を強く推奨。古いスクリプトは新しい Firefox では正常に動作しない可能性がある。</p><p>📝 Firefox の旧バージョン（ESR バージョンを除く）を使用している場合、このスクリプトの更新は通知されない。</p> |
| `checkUpdateAutoApply` | <p>🔸 **更新の自動適用**</p><p>新しいバージョンがある場合にスクリプトファイルを自動更新（上書き）：</p><ul><li>`1`－無効</li><li>`2`－有効</li><li>`3`－有効（通知なし）、通知されない軽微な変更や修正の更新も自動的に受け取り</li></ul> |
| `checkUpdateFrequency` | <p>🔸 **更新チェック頻度**</p><p>新バージョンの確認頻度（日単位）。最小値：`1`。</p> |
| `currentVersion` | <p>🔸 **現在のバージョン**</p><p>現在使用しているバージョン。</p> |
| `debugMode` | <p>🔸 **デバッグモード**</p><p>⛔ 一般向けではない。</p> |
| `incompatible` | <p>🔸 **互換性警告**</p><p>この項目は互換性のないバージョンの Firefox を実行している場合にのみ表示される。変更すると、Firefox の起動時に再び互換性警告が表示される。</p> |

### Firefox の組み込み設定

| 項目（接頭辞なし） | 説明 |
| ------------- | ------------- |
| `browser.compactmode.auto.threshold` | <p>🔸 **自動コンパクト閾値**</p><p>コンパクトモードでのタブの高さをウィンドウコンテンツの高さで割った比率がこの値を超える場合、コンパクトモードに切り替わる。Firefox 154 以降で自動ウィンドウ密度を選択した際のみ作用。</p><p>📝 高さ以外の要因でも切り替えが発生する。</p> |
| `browser.tabs.dragDrop.createGroup.delayMS` | <p>🔸 **ドラッグでグループ化遅延**</p><p>ドラッグしてグループ化を開始するま遅延時間（ミリ秒）。Firefox 115 では非対応。</p> |
| `browser.tabs.dragDrop.createGroup.enabled` | <p>🔸 **ドラッグでグループ化**</p><p>タブを他のタブにドロップした際にグループ化。Firefox 115 では非対応。</p> |
| `browser.tabs.dragDrop.dragToPin.enabled` | <p>🔸 **ドラッグでピン留め操作**</p><p>同じウィンドウにドラッグ＆ドロップによるピン留め・外すの動作を有効化。例：タブをピン留めされたタブにドロップするとピン留めされる。この名前で新しい真偽設定を作成し切り替える。</p> |
| `browser.tabs.dragDrop.moveOverThresholdPercent` | <p>🔸 **ドラッグ移動の重なり閾値**</p><p>ドラッグして移動する際に必要な重なりの割合。`100 - n` がグループ化のしきい値を定義する。例えば値が `80` の場合、20% 以上重なればグループ化され、80% 以上重なれば移動される。値は `0`〜`100`。以下の場合は値が `50` に固定される：<ul><li>別の段へ移動する場合</li><li>Firefox 115 を使用している場合</li><li>ドラッグによるグループ化が無効化されている場合</li><li>`dynamicMoveOverThreshold` が有効な特定のシナリオ</li></ul></p> |
| `browser.tabs.dragDrop.multiselectStacking` | <p id="multiselectStacking">🔸 **ドラッグ時のスタッキング**</p><p>タブのドラッグ時にスタッキング（積み重ね）を有効化。この名前で新しい真偽設定を作成し切り替える。</p> |
| `browser.tabs.dragDrop.pinInteractionCue.delayMS` | <p>🔸 **ピン留めインジケーター表示遅延**</p><p><a href="#hidePinnedDropIndicator">ピン留めインジケーター</a>を表示するま遅延時間（ミリ秒）。Firefox 115 では非対応。</p> |
| `browser.tabs.tabClipWidth` | <p>🔸 **閉じるボタン表示幅**</p><p>このサイズを超えるタブには閉じるボタンを表示。変更後、新しいウィンドウで有効になる。値が：<ul><li>`tabMaxWidth` 以上の場合－非選択タブには閉じるボタンを非表示</li><li>`browser.tabs.tabMinWidth` 未満の場合－非選択タブには常に閉じるボタンを表示</li></ul></p> |
| `browser.tabs.tabMinWidth` | <p>🔸 **タブ最小幅**</p><p>通常タブの最小幅（周囲の余白を含む）を指定。最小値：`50`。</p> |
| `browser.theme.windows.accent-color-in-tabs.enabled` | <p>🔸 **アクセントカラー適用**</p><p>既定のテーマを使用している場合、ツールバーにシステムのアクセントカラーを適用（Windows 10 および 11 のみ、タイトルバーへのアクセントカラー適用が有効な場合）。</p> |
| `ui.prefersReducedMotion` | <p id="reducedMotion">🔸 **視覚効果を減らす**</p><p>大部分のアニメーションを無効化：</p><ul><li>`0`－しない</li><li>`1`－常に</li><li>未設定－システムに従う</li></ul> |
| `widget.windows.mica` | <p>🔸 **Mica スタイル**</p><p>Windows 11 でウィンドウの透明効果を適用。</p> |
| `widget.windows.mica.toplevel-backdrop` | <p>🔸 **Mica 背景効果選択**</p><p>ウィンドウ背景効果の選択肢（Windows 11）：<ul><li>`0`－自動</li><li>`1`－Mica</li><li>`2`－Acrylic</li><li>`3`－Mica Alt</li></ul></p> |

## 変更履歴
📥 [最新版をダウンロード](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/MultiTabRows@Merci.chao.uc.js)（右クリックして保存）

[**バージョン 4.15.5**](https://github.com/Merci-chao/userChrome.js/raw/36a9e73ec33e41bf1577cd1b1acb43f3fc8bfd91/MultiTabRows@Merci.chao.uc.js)
- Firefox 164 への更新。
- タブグループボタンからタブグループを復元する際のアニメーションを追加。

[**バージョン 4.15.4**](https://github.com/Merci-chao/userChrome.js/raw/0f082d41b3d51a0f4d46f2110a7e7a95367e1173/MultiTabRows@Merci.chao.uc.js)
- 最初または最後の表示段にある分割ビューをドラッグした際、スクロール位置が不正になる場合がある問題を修正。
- Firefox 163 に対応。

[**バージョン 4.15.3**](https://github.com/Merci-chao/userChrome.js/raw/bb1605bb0e1efe91981a193123148e8fbcf047ff/MultiTabRows@Merci.chao.uc.js)
- `dragToGroupHighlight` を追加：グループ化される際にドラッグ中のタブを強調表示。Nova が適用されている場合に利用可能。
- Firefox 162 に対応。

[**バージョン 4.15.2**](https://github.com/Merci-chao/userChrome.js/raw/c444f36d73cbd9a0fec2cb6505068db78bbd4577/MultiTabRows@Merci.chao.uc.js)
- 改善
  - Firefox 161 に対応。
- 修正
  - 特定の状況下で複数のタブをドラッグした際に発生するエラーおよびアニメーションの不具合。
  - タブグループを折りたたんだ際、カーソルがタブバーから離れてもタブのサイズが即座に解放されない場合がある問題。

[**バージョン 4.15.1**](https://github.com/Merci-chao/userChrome.js/raw/e83c452d1dd3c44a26d19736a94ffd8d7f3938d2/MultiTabRows@Merci.chao.uc.js)
- 特定の状況下でタイトルバーを表示した際の以下の問題を修正：
	- `themeGradientOpacity` が利用できない問題。
	- 浮動領域の背景が欠落する問題。

<details>
<summary>旧バージョン</summary><p></p>

[**バージョン 4.15**](https://github.com/Merci-chao/userChrome.js/raw/fc56af7ed06d1fcf65e3d674a99028f23bc64d1f/MultiTabRows@Merci.chao.uc.js)
- 改善
	- macOS に対応。
	- Linux にてウィンドウ操作ボタンの左側表示に対応。
- 改修
	- Firefox 140 のサポートを終了。
	- `previewPanelNoteEditable` は Firefox 160 以降で動作しなくなり、削除される。
- 修正
	- タブバーが上部にない場合、ウィンドウ操作ボタンの自動非表示が期待通りに動作しなかった。
	- カスタムテーマで `themeGradientOpacity` が利用できなかった。
	- タブバーが上部にある際、ウェブアプリでナビゲーションツールバーの背景色が正しく表示されなかった。
	- サポートされていないアイテムをタブバーの上端または下端へドラッグした際にタブがスクロールしてしまった。

[**バージョン 4.14**](https://github.com/Merci-chao/userChrome.js/raw/6ef3e1fc3e0eb55bdbd51c00336c054ce00820e9/MultiTabRows@Merci.chao.uc.js)
- 改善
	- 「操作ボタンを自動非表示」関連：
		- カーソルが上部の角からウィンドウ外へ出た際にウィンドウ操作ボタンを一時表示。
		- `controlButtonsAutoHideOnTriggerExit` は最大化ウィンドウのみに適用し、Windows では既定で有効化。
	- Firefox 159 に対応。
- 修正
	- Linux で `hideDragPreview` が期待通りに動作しない問題。
	- 軽微なレイアウト問題。

[**バージョン 4.13**](https://github.com/Merci-chao/userChrome.js/raw/cd493f61adfceab7f1e89da94aba821f34c8767f/MultiTabRows@Merci.chao.uc.js)
- 変更
	- Firefox 156 未満のバージョンでの Nova サポートを削除。
- 改善
	- Firefox 158 への更新。
	- 軽微なコードリファクタリング。
- 修正
	- 複数のタブを端に移動して上下スクロールしようとした際に発生する視覚的な不具合。
	- `autoCollapse` 有効時にタブ展開後、予期せずスクロールする問題。

[**バージョン 4.12.2**](https://github.com/Merci-chao/userChrome.js/raw/8f2950b0c9a3011eeeea2745a8ba63c1b5af44a6/MultiTabRows@Merci.chao.uc.js)
- ドラッグスクロールが正しく機能しなくなる回帰バグを修正。

[**バージョン 4.12.1**](https://github.com/Merci-chao/userChrome.js/raw/bf33586088722b10a92eb75503823ecfcb67ea0c/MultiTabRows@Merci.chao.uc.js)
- 修正
	- 最初の段での分割ビューのタブを閉じた際に一時的にレイアウトがずれる問題。
	- 既定テーマとインストールしたの Nova テーマを切り替える際に、グラデーションの不透明度が正しく適用されない問題。

[**バージョン 4.12**](https://github.com/Merci-chao/userChrome.js/raw/10f6007f21f1c914096be5bcc8c7fc5e83aeb77f/MultiTabRows@Merci.chao.uc.js)
- 追加
	- `controlButtonsAutoHideOnTriggerExit` を追加：カーソルがトリガー領域から離れると、操作ボタンが非表示になる。操作ボタンを自動非表示用。
- 改修
	- `nativeWindowStyleToolbarColorOpacity`、`nativeWindowStyleURLBarColorOpacity`、`nativeWindowStyleToolboxGradientOpacity` をそれぞれ `toolbarColorOpacity`、`urlBarColorOpacity`、`themeGradientOpacity` にリネームし、`nativeWindowStyle` への依存を削除。
	- `tabsAtBottom` 使用時かつ Nova 無効時に、`toolbarColorOpacity` を `100` に設定することでツールバーの背景色を復元できるようになった。
	- `tabHorizontalMargin` は分割ビューのタブの外側垂直余白に影響しなくなった。
	- 更新チェックの仕組みを 24 時間単位ではなく日付単位に変更。
- 改善
	- Firefox 156 と 157 への更新。
	- 新しい Firefox で更新チェックを無効にした古いバージョンのスクリプトを使用すると、互換性警告が表示されるようになった。
- 修正
	- タッチデバイスでスクロールやドラッグ＆ドロップ操作を行う際に発生する問題。

<details>
<summary>軽微な更新</summary><p></p>

[**バージョン 4.11.2.1**](https://github.com/Merci-chao/userChrome.js/raw/b8846ab17bd779b41c1b1cf1f20a8dad463b22c5/MultiTabRows@Merci.chao.uc.js)
- Firefox 155 における Nova の軽微な表示上の不具合を修正。
</details>

[**バージョン 4.11.2**](https://github.com/Merci-chao/userChrome.js/raw/87bb5aed31a006dfe1cfc007db0a532e02b130a3/MultiTabRows@Merci.chao.uc.js)
- Firefox 156 への更新。
- インジケーターを使ってタブを移動する際に発生する軽微な表示上の不具合を修正。

[**バージョン 4.11.1**](https://github.com/Merci-chao/userChrome.js/raw/45dca2a1c86c8afd1bd857b8bb44ad2054284e1f/MultiTabRows@Merci.chao.uc.js)
- `rowIncreaseEvery` を `0` に設定し、ウィンドウ幅が `rowStartIncreaseFrom` より狭い場合に不正な挙動が発生するリグレッションを修正。
- Firefox 156 への更新。

[**バージョン 4.11**](https://github.com/Merci-chao/userChrome.js/raw/d3da1d1faa0891d107bad3b9708c342044b5d152/MultiTabRows@Merci.chao.uc.js)
- 追加
	- `nativeWindowStyleToolboxGradientOpacity` を追加：テーマのグラデーション画像の不透明度。ツールバー領域にグラデーション画像を適用するテーマを使用している場合にのみ利用可能（例：Firefox 155+ 用 Nova テーマ）。
	- Windows 7 および 8 で `nativeWindowStyle` を使用できるようにした。
- 改善
	- Firefox 155 への更新。
	- 特殊なケースで、タブを前の行の先頭までドラッグした際の挙動が改善された。
	- アニメーション関連のコードをリファクタリングした。
- 修正
	- 一部の状況で、ピン留めされたタブのサイズが公式デザインと異なっていた。
	- 唯一のはみ出したタブを閉じた後でも、タブバーが意図せずスクロール可能なままになる場合があった。
	- 最後のタブを閉じる際、`prefs.tabsUnderControlButtons` が `2` に設定されていない場合、直前のタブが正しくリサイズされず、閉じるボタンがカーソルの下に残らない場合があった。
	- 新しいタブボタンの角丸半径が制限され、ある時点以降タブと一致しなくなった。
	- タブバーをブラウザコンテンツの下に配置した場合、プレビューパネル内の「ノート追加」ボタンの操作が困難になることがあった。
	- 軽微なアニメーションの不具合。
- 回帰バグ修正
	- タブを閉じた後、カーソルがタブバーから外れると、タブがロックされたサイズを解除しない場合があった。

[**バージョン 4.10.1**](https://github.com/Merci-chao/userChrome.js/raw/636cb568f5219aa8339a0b0c2a316e6da1c5e551/MultiTabRows@Merci.chao.uc.js)
- `Error.stackTraceLimit` が読み取り専用のケースを処理するようにした。

[**バージョン 4.10**](https://github.com/Merci-chao/userChrome.js/raw/00f690f1d47437e3c31acdc25a18488ad6829931/MultiTabRows@Merci.chao.uc.js)
- 追加
	- `tabCornerRadius` を追加：タブの角丸半径を調整。`-1` に設定すると既定値が適用される。
	- Firefox 154 以降の Nova 自動ウィンドウ密度機能をサポートするために、`tabContentHeightCompact`、`tabHorizontalPaddingCompact`、`tabVerticalMarginCompact` を追加。
- 改修
	- `pinnedTabsFlexWidthIndicator` は既定で `true` となり、垂直タブモードのスタイルに合わせて、ピンアイコンの代わりにタブ上に淡い背景を表示。
	- `hamburgerMenuOnTabBar` を `false` に設定すると、スマートウィンドウ使用時に Firefox のメニューボタンがナビゲーションツールバーに固定されるようになった。
	- `autoCollapseDelayCollapsing`、`floatingBackdropOpacity`、`scrollButtonsSize` の既定値が調整された。
	- `tabsAtBottom` が有効な場合に、`hideEmptyPlaceholderWhenScrolling` を無効化できるようになった。
- 改善
	- `floatingBackdropClip` を有効化した際、浮動領域に角丸が適用されるようになった（Firefox 148+）。
	- Nova への更新。
	- Firefox 153 と 154 への更新。
	- 特定の状況でタブを閉じる、またはグループを折りたたむ際の操作性を改善。
	- ツールバーをカスタマイズする際、タブが 1 段に折りたたまれるようになり、操作性が向上した。
	- 「タブを先頭・末尾へ移動」ショートカットにアニメーションを追加。
	- ピン留めされたタブを右側の空き領域へドラッグすると、ピン留めを外すことができるようになった。
- 修正
	- 複数のタブをウィンドウからドラッグし、別のウィンドウにドロップしなかった場合にタブが消えてしまった。
	- タブをタブバーから垂直にドラッグして分離する際に必要な距離が、公式設計通りに動作しなかった。
	- タブバーをブラウザーコンテンツの下に配置した際、全画面動画の下に余白が表示された。
	- 古いバージョンの Firefox で、コンテナーラインの位置が正しくなかった。
	- `autoCollapse` 関連：
		- Firefox 140 で、アドレスバーが展開されたタブバーを覆ってしまった。
		- 全画面表示モードでタブバーをブラウザーコンテンツの下に配置した際、タブが完全に表示されなかった。
	- レイアウト、アニメーション、ドラッグ＆ドロップに関する軽微な不具合。

- 回帰バグ修正
	- 全画面表示モードでテーマの背景画像が正しく表示されなかった。
	- タブバーがブラウザーコンテンツの下に表示された際、一部テーマが正しく表示されなかった。
	- オーディオボタン関連：
		- `pinnedTabsFlexWidth` を有効化した際、ピン留めされたタブ上の位置が正しくなかった。
		- テーマと併用して `nativeWindowStyle` を有効化した際、背景色が欠落。

[**バージョン 4.9.2**](https://github.com/Merci-chao/userChrome.js/raw/e98e4168878018501e916ee53e8a57475fde5d62/MultiTabRows@Merci.chao.uc.js)
- 改善
	- テーマカスタマイズ拡張との互換性を改善。
	- Nova への更新。

[**バージョン 4.9.1**](https://github.com/Merci-chao/userChrome.js/raw/de38d8381282d4097ac7a0c83dbaf9bb169246a0/MultiTabRows@Merci.chao.uc.js)
- 回帰バグ修正
	- リンクやブックマークをタブバーにドロップしてタブを開くことができなかった。
	- Windows 7 と 8 でタブバーの背景が不透明になった。

[**バージョン 4.9**](https://github.com/Merci-chao/userChrome.js/raw/dcd1edf80d34213cc10beb57c702a38fa3818197/MultiTabRows@Merci.chao.uc.js)
- 追加
	- `nativeWindowStyle` に新しいサブ設定を追加：
		- `nativeWindowStyleToolbarColorOpacity`：ツールバーの背景色と、ナビゲーションツールバーとタブバーの間にある区切り線の不透明度。タブバーが上部にある場合、または Firefox Nova が有効になっている場合に利用可能。
		- `nativeWindowStyleURLBarColorOpacity`：アドレスバーと検索バーの背景色の不透明度。
	- `hamburgerMenuOnTabBar` を追加（Firefox 153+）：`false` に設定すると、Firefox スマートウィンドウが利用可能な場合に Firefox メニューボタン（☰）をナビゲーションツールバーに戻す。
- 改善
	- テーマとのサポートと互換性を改善：
		- 繰り返し背景画像を持つテーマに対して `themeImageSize` が利用可能になった。非表示のメニューバーのためにサイズを確保する必要もなくなった。
		- 背景画像を持つテーマに対して `nativeWindowStyle` が利用可能になった。これにより、透過パターンでデザインされたテーマの背景色を削除できる。
		- 複数の画像レイヤーを持つテーマをサポート。
		- タブバーがブラウザーコンテンツの下に表示されている場合、一部のテーマの表現が改善された。
		- Firefox 152 以降の Nova UI デザインへの更新。
	- 非互換の Firefox バージョンで実行している場合に警告を表示。
- 修正
	- 特殊なケースや複数タブをドラッグする際のアニメーションの不具合。
	- 軽微な表示上の問題。

[**バージョン 4.8.1**](https://github.com/Merci-chao/userChrome.js/raw/7b465c52edf88e2175afe29c35996cd4f71aa1b9/MultiTabRows@Merci.chao.uc.js)
- Firefox ESR バージョン（140）へのサポート。

[**バージョン 4.8.0.1**](https://github.com/Merci-chao/userChrome.js/raw/802f2c376de9b24ff6708a4607c3545f850714bb/MultiTabRows@Merci.chao.uc.js)
- `currentVersion` を追加：現在のバージョンを表示。

[**バージョン 4.8**](https://github.com/Merci-chao/userChrome.js/raw/9a9c6cd694b60b8f4ae6069e468450cc4d2f26e4/MultiTabRows@Merci.chao.uc.js)
- 追加
	- `controlButtonsAutoHide` および関連設定を追加：ウィンドウの操作ボタンを非表示にし、カーソルが右上隅に入ったときに表示されるようにする。
- 変更
	- `security.allow_unsafe_dangerous_privileged_evil_eval` が有効化されていることに依存しなくなった。他のスクリプトで必要ない場合は、`false` にリセットしてください。
- 改善
	- Firefox 152 の Nova UI デザインへのサポート。
	- `tabsAtBottom` を `-1` に設定した場合：
		- 全画面表示モードでタブバーを非表示にできるようになった。
		- タブバー項目のメニューは既定で上方向に開く。
	- Firefox 152 への更新。
	- メディアボタンのレイアウトを細かく改善。
- 修正
	- 潜在的なメモリリークの問題。
	- `tabsAtBottom` が有効化されているとき、サイドバーの背景色とアイコンの色が正しく表示されなかった。
	- 特殊なケースで発生するアニメーションの問題。
	- 一部のテーマでタブをドラッグ中に、積み重ね表示が乱れて見える問題。
	- 軽微な表示上とレイアウトの問題。

[**バージョン 4.7.2**](https://github.com/Merci-chao/userChrome.js/raw/e907a3752a237595c93c9c6b69f228b612af1569/MultiTabRows@Merci.chao.uc.js)
- 「閉じたタブをひらきなおす」機能が動作しなくなる問題を修正。 

[**バージョン 4.7.1**](https://github.com/Merci-chao/userChrome.js/raw/d684754c50e71e0c0d4159948837e099a02f323a/MultiTabRows@Merci.chao.uc.js)
- 折りたたまれたタブグループ内のタブとの間で切り替える際、いずれかが分割ビューに属している場合に発生していた問題を修正。
- タブバーがスクロール可能・不可能に切り替わる際、新しいタブボタンにアニメーションを追加。

[**バージョン 4.7**](https://github.com/Merci-chao/userChrome.js/raw/798b230f25123a0556f0fc0c80ed156fd497f600/MultiTabRows@Merci.chao.uc.js)
- 改善
	- インジケーターで移動するとき、タブをグループ化するためのドラッグ操作に対応。`browser.tabs.dragDrop.createGroup.enabled` または `browser.tabs.dragDrop.createGroup.delayMS` を変更して挙動を調整。
- 変更
	- `animateTabMoveMaxCount` を `animateTabMoveUnderLimit` に置き換え：表示されているタブ数が指定数に達したときは、インジケーターで移動する。
- 修正
	- 一部のスクリプトローダー使用時に更新を直接適用できなかった。
	- `tabsAtBottom` が有効な場合に、ウェブアプリに関連する問題。
	- インジケーターで移動するとき：
		- 特殊なケースでタブが揺れることがあった。
		- タブバーがスクロール可能なとき、新しいタブボタンが隠れなかった。
	- 特殊なケースで発生する軽微な表示上の不具合。

<details>
<summary>軽微な更新</summary><p></p>

[**バージョン 4.6.1.1**](https://github.com/Merci-chao/userChrome.js/raw/4e12d4cda2b3d4239901a72fe0786aa12f20883f/MultiTabRows@Merci.chao.uc.js)
- Firefox 151 への更新。
- タブノートを有効にした直後に「ノートを追加」項目が表示されない不具合を修正。
</details>

[**バージョン 4.6.1**](https://github.com/Merci-chao/userChrome.js/raw/05a819fa133b8814693f2cbe2300770657311fc6/MultiTabRows@Merci.chao.uc.js)
- `themeImageSize` に新しいオプションを追加：`-1`－画像の元のサイズ。

[**バージョン 4.6**](https://github.com/Merci-chao/userChrome.js/raw/10479eb67e6851bb17cbade0aa3861e353bcc942/MultiTabRows@Merci.chao.uc.js)
- 追加
	- ブラウザ下部にタブバーを配置できるようになった（`tabsAtBottom` を `-1` に設定することで有効）。
	- `dynamicThemeImageSize` を `themeImageSize` に置き換え、新しいオプションを提供。
- 改善
	- インジケーターを使って移動する時が Firefox ネイティブ関数に依存せず、正しい結果を返すようになった（`animateTabMoveMaxCount` と `animateTabMoveShiftKeyToPause` に関連）。
	- 不要なアニメーションを減らしてパフォーマンスを向上。
	- 最後の段で唯一のタブを閉じる際の挙動を改善。
	- Firefox 150 と 151 への対応。
	- ネットワークエラーが発生した場合、アップデートチェックは翌日に再試行される。
- 修正
	- 1 段だけ許可されている場合の不具合。
	- インジケーターを使ったタブ移動の不具合。
	- 背景画像を繰り返し使用したテーマが正しく動作しなかった。
	- タブバーが極端に狭いときに Firefox がフリーズする可能性があった。
	- `gapAfterPinned` は一部のケースでは動作しなかった。
	- 特殊なケースで発生する軽微なレイアウトと表示上の不具合。

[**バージョン 4.5.1**](https://github.com/Merci-chao/userChrome.js/raw/e109f1131ea71e4d94e5c99f8f8d977af9ceba8a/MultiTabRows@Merci.chao.uc.js)
- 改善
	- タブバー内のボタンとタブの角の丸みは、タブの内容部分の高さと水平余白が一定の水準まで減ると減り始める。
	- Firefox 150 への更新。
	- 分割ビューの区切り線を微調整。
- 修正
	- タブノート機能を無効にした際、タブプレビューパネルが誤ってシフトされた。
	- タブをドラッグした後、オーディオアイコンと閉じるボタンが更新されなかった。
	- 特殊なケースでの起動時に発生した軽微なレイアウト問題。

<details>
<summary>軽微な更新</summary><p></p>
	
[**バージョン 4.5.0.1**](https://github.com/Merci-chao/userChrome.js/raw/1f0f7f439884512fc882c308452b3a504f9489c9/MultiTabRows@Merci.chao.uc.js)
- 特殊なケースでの軽微なレイアウト問題を修正。

</details>

[**バージョン 4.5**](https://github.com/Merci-chao/userChrome.js/raw/4aaf427455b1873ac386f7c2074c7c0474564a30/MultiTabRows@Merci.chao.uc.js)
- 変更
	- `disableDragToPinOrUnpin` を削除し、代わりに組み込みの設定 `browser.tabs.dragDrop.dragToPin.enabled` を使用。
	- `dragToGroupTabs` を削除し、代わりに組み込みの設定 `browser.tabs.dragDrop.createGroup.enabled` を使用。
- 改善
	- ドラッグ時のパフォーマンスを改善。
	- Firefox 149 と 150 への更新。
	- タブグループのドラッグ＆ドロップの挙動に軽微な調整。
	- スクロールボタンとシャドウの幅を調整。
- 修正
	- 複数のタブをまとめてドラッグすると、順序が正しくない場合があった。
	- ウィンドウをリサイズした際、選択したタブへスクロールされなかった。
	- `autoCollapse` 機能の軽微なバグ。
	- ドラッグ中にスクロールすると発生する軽微な問題。
	- `showScrollShadow` は Firefox 115 で動作しなかった。
	- 特殊なケースで発生する軽微な表示不具合。

[**バージョン 4.4**](https://github.com/Merci-chao/userChrome.js/raw/1cd561a9b926abe7d6ee00f39c8347efed860133/MultiTabRows@Merci.chao.uc.js)
- 追加
	- `showScrollShadow` を追加：タブバーがスクロール可能な場合、上下の端にシャドウを表示し、Firefox のインターフェースデザインに合わせる。
	- `animateTabMoveShiftKeyToPause` を追加：`Shift` キーを押している際、ドラッグ＆ドロップのアニメーションを一時停止し、代わりにドロップインジケーターを表示する。備考：Firefox のバグにより、特定のシナリオではドロップ位置が期待通りに動作しない可能性がある。
	- `smartWindowButtonOnNavBar` を追加（Firefox 149 以降）：Firefox スマートウィンドウ切り替えボタンをナビゲーションツールバーに移動。`tabsAtBottom` が有効な場合は強制的に有効化される。
- 改善
	- スクロールやドラッグをより容易にするため、タブバー上方にドラッグスペースを追加（タブバーが最上部でない場合のみ）。
	- 互換性の更新：
		- Firefox スマートウィンドウ機能；
		- Firefox 149。
	- `tabsAtBottom` が有効な場合：
		- タブバー下の追加ドラッグスペースが確保されている；
		- DLP ボタンをナビゲーションツールバーへ移動。
- 修正
	- 特定の状況ごとに発生する複数のドラッグ＆ドロップの問題。

[**バージョン 4.3.1**](https://github.com/Merci-chao/userChrome.js/raw/4393a0f31b062811872d658884fe1f4803a5eb03/MultiTabRows@Merci.chao.uc.js)
- 改善
	- ドロップインジケーターの横にピン留め・外すアイコンを表示し、ドラッグ操作でピン留め・外すを識別できるようになった。
	- Firefox 149 に対応。
- 修正
	- ピン留めされたタブが多数ありウィンドウが狭い場合、Firefox はドラッグ＆ドロップした後にフリーズする可能性があった。
	- タブバーがスクロール可能な場合、一部の状況でピン留めされたタブを並べ替えることができなかった。
	- 不要なレイアウト更新が行われた問題。
	- 特殊な場合にドラッグ＆ドロップした際の軽微な表示上の問題。
	- 特別な場合における外観上の軽微な問題。

[**バージョン 4.3**](https://github.com/Merci-chao/userChrome.js/raw/8e58bd0162eefb9f258257249dcd10172943826a/MultiTabRows@Merci.chao.uc.js)
- 新規
	- `lastRowTabsFlexible` を追加：多段がある場合、最後の段のタブ幅を伸縮自在にする。`justifyCenter` が `2` の場合は強制的に有効化される。
	- `positionPinnedTabs` を追加：タブバーがスクロール可能な時、ピン留めされたタブを通常タブの前にグリッドとして配置。
	- `newTabButtonAfterLastTab` を追加：「新しいタブ」ボタンを最後のタブの後に配置。無効化されている場合、ツールバーのカスタマイズで指定された位置に従う。備考：タブの直後に置かれた場合のみ最後のタブの後に固定される。
	- `previewPanelShiftedAlways` を追加：一段しかない場合でもプレビューパネルをシフト。
- 改善
	- `justifyCenter` が `1` の時、タブを閉じたりグループを折りたたむ際にタブサイズを固定できるようになった。
	- タブグループのアニメーションを改善。
	- 細かな操作上の詳細を微調整。
	- Firefox 149 に対応。
	- タブノート関連の更新。
- 修正
	- 一時的なレイアウト問題：
		- 完全に折りたたまれていないグループをウィンドウ外へドラッグした時；
		- 段の最初または最後のタブを閉じた時；
		- タブをドラッグしてグループ化した時。
	- 特殊ケースのドラッグやアニメーションにおける軽微な問題。

[**バージョン 4.2**](https://github.com/Merci-chao/userChrome.js/raw/00c0f19da45e1a391a96c5d7203c4a2413cd9360/MultiTabRows@Merci.chao.uc.js)
- 新規
	- `previewPanelShifted` を追加：多段がある場合にプレビューパネルをシフトし、下の段の項目が使いにくくなる影響を軽減。`previewPanelNoteEditable` が `true` の場合のみタブに影響。Firefox 115 では非対応。
		- `0`－無効
		- `1`－グループ用
		- `2`－タブ用
		- `3`－両方用
	- `previewPanelNoteEditable` を追加（Firefox 148 以降）：タブプレビューパネルにカーソルを合わせると、内部のノートを編集可能。
- 修正
	- タブを連続かつ高速で閉じるとウィンドウが最大化・復元されていた問題。
	- 非選択タブのオーディオボタンをドラッグすると発生していた不具合。
	- 特定のケースで最後のタブを閉じた際のタブサイズ固定の問題。
	- 分割ビューの外観を元のデザインに合わせて調整。
	- タブ一覧から未選択のタブをドラッグしてタブバーにドロップした際、誤ったタブが移動。
	- Ctrl キーを押して分割ビューのドラッグを開始した際に発生していた問題。
	- 旧バージョンの Firefox におけるタブグループラベルのレイアウト問題。
	- レイアウトとアニメーションの軽微な不具合。

[**バージョン 4.1.3**](https://github.com/Merci-chao/userChrome.js/raw/6c0a12ca3fb872c3f5b4c644454b6b7b69b38eef/MultiTabRows@Merci.chao.uc.js)
- 修正
	- 特定のケースで、ピン留めされたタブがありタブバーがスクロール可能になると、Firefox がフリーズする可能性があった。
	- Firefox 115 において、ピン留めされたタブで `tabHorizontalMargin` が機能しなかった。
	- 特定のケースで、`tabContentHeight` を変更するとレイアウトの問題が発生。
	- 特定のケースで、about:config で `tabVerticalMargin` が欠落する可能性があった。

<details>
<summary>軽微な更新</summary><p></p>

[**バージョン 4.1.2.5**](https://github.com/Merci-chao/userChrome.js/raw/c6e59860ed977aec878ce0550c5a7f0b8327d0b9/MultiTabRows@Merci.chao.uc.js)
- ミニオーディオボタンの余白を調整し、タブラベルとの重なりを防止。

[**バージョン 4.1.2.4**](https://github.com/Merci-chao/userChrome.js/raw/d6f43131d380eb5159fdd6a845ed184d20618ccb/MultiTabRows@Merci.chao.uc.js)
- スクロール可能なタブバーでピン留めされたタブを別ウィンドウに移動した際に発生するレイアウトの問題を修正。
- ピン留めされたタブを閉じる際に発生する表示上の問題を修正。

[**バージョン 4.1.2.3**](https://github.com/Merci-chao/userChrome.js/raw/3c4e92e7733abd23a720d91687ee84121b716407/MultiTabRows@Merci.chao.uc.js)
- `tabContentHeight` が `30` 未満の場合（コンパクトモード）にタブのセカンダリラベルを非表示（外国語版のみ）。
- 分割ビューでタブの高さがコンパクトすぎる場合に調整。
- `checkUpdateAutoApply` の既定値は `1` に変更されたが、`0` と同じ効果がある。

[**バージョン 4.1.2.2**](https://github.com/Merci-chao/userChrome.js/raw/2f2ed90bffb0d8c36ed9ad1a9e93030a4b2e7390/MultiTabRows@Merci.chao.uc.js)
- 前回バージョン以降、Firefox 115 でオーディオボタンのビジュアル問題を修正。

[**バージョン 4.1.2.1**](https://github.com/Merci-chao/userChrome.js/raw/e1897daad71fb35903eb129f90f7799ae1a0bead/MultiTabRows@Merci.chao.uc.js)
- 分割ビューでタブを閉じる際、`tabMaxWidth` がある一定値より小さい場合に発生する表示上の不具合を修正。
- Firefox 147 以降におけるタブノートアイコンのサポートを更新。
</details>

[**バージョン 4.1.2**](https://github.com/Merci-chao/userChrome.js/raw/d7accbd33d613703bbf3f88bf085369b5aa43072/MultiTabRows@Merci.chao.uc.js)
- 修正
	- `tabMaxWidth` が Firefox 146 以降で動作しない問題。

[**バージョン 4.1.1**](https://github.com/Merci-chao/userChrome.js/raw/2605d71e35fe3d3811ff795695581d3d957ab54d/MultiTabRows@Merci.chao.uc.js)
- 改善
	- Firefox 148 への対応を更新。
- 修正
	- v4.1 以降、`pinnedTabsFlexWidth` を有効化した際のピン留めされたタブの余白の不具合を修正。

<details>
<summary>軽微な更新</summary><p></p>

[**バージョン 4.1.0.7**](https://github.com/Merci-chao/userChrome.js/raw/4f41b6419194e5be3883ebd9c332386573459ccd/MultiTabRows@Merci.chao.uc.js)
- v4.1 以降、他のスクリプトと競合する可能性のある問題を修正。

[**バージョン 4.1.0.6**](https://github.com/Merci-chao/userChrome.js/raw/131ae1fe0a6893515a238d4e996e0346f0587e5e/MultiTabRows@Merci.chao.uc.js)
- スクリプトローダーによって `security.allow_unsafe_dangerous_privileged_evil_eval` がロックされたケースを処理。

[**バージョン 4.1.0.2**](https://github.com/Merci-chao/userChrome.js/raw/d4ba5f8d43c6e68e42ada1cd8f2108b55d7c444c/MultiTabRows@Merci.chao.uc.js)
- `tabVerticalMargin` の値に合わせてグループラインのサイズを調整し、見栄えを改良。

</details>

[**バージョン 4.1**](https://github.com/Merci-chao/userChrome.js/raw/915d87a20b0dbaacbb1b3ac5709dede2bc02cbd0/MultiTabRows@Merci.chao.uc.js)
- 新規
	- タブの高さと間隔を制御するために `tabContentHeight`、`tabVerticalMargin`、`tabHorizontalPadding`、`tabHorizontalMargin` を追加。既定値より狭く設定するのは推奨されない。Firefox はコンパクト用に設計されていないため、予期しない不具合が起こる可能性がある。これらの設定は `userChrome.css` のルールで上書きされ、効果がなくなる場合がある。
- 改善
	- タブバーが過度にコンパクトな時のレイアウトを調整。
	- アップデート通知 UI を調整。
- 修正
	- `tabsAtBottom` を有効にした時に通知バーの位置が誤っていた。

<details>
<summary>軽微な更新</summary><p></p>

[**バージョン 4.0.2.3**](https://github.com/Merci-chao/userChrome.js/raw/5b908e70e03a724c9c7bee6208ede691498e6f13/MultiTabRows@Merci.chao.uc.js)
- about:config 内の設定の依存関係を更新。

[**バージョン 4.0.2.2**](https://github.com/Merci-chao/userChrome.js/raw/6fe214ec244687756c2f238c8af21a2864c1e81d/MultiTabRows@Merci.chao.uc.js)
- タブグループに関連する軽微なアニメーションを修正。

[**バージョン 4.0.2.1**](https://github.com/Merci-chao/userChrome.js/raw/8b5df9cd8f39e2a19405f53d18cd87df8d7a0485/MultiTabRows@Merci.chao.uc.js)
- Firefox のバグ修正 [#1997096](https://bugzilla.mozilla.org/show_bug.cgi?id=1997096) をフォローアップ。

</details>

[**バージョン 4.0.2**](https://github.com/Merci-chao/userChrome.js/raw/fcc877abb73d14e2be2743d4c056ca7881d40c32/MultiTabRows@Merci.chao.uc.js)
- 修正
	- v4.0 以降、オーディオボタン付きのタブがあるときにレイアウトの問題が発生する場合があった。

[**バージョン 4.0.1**](https://github.com/Merci-chao/userChrome.js/raw/03f755577005868ecb0960c77189d28d56336974/MultiTabRows@Merci.chao.uc.js)
- 修正
	- 新規インストール時にスクリプトが失敗。
	- v4.0 以降、ウィンドウ間でタブを移動できなくなった。

[**バージョン 4.0**](https://github.com/Merci-chao/userChrome.js/raw/ea2ce83a7cbfabae30c0e3f873769b62619e2894/MultiTabRows@Merci.chao.uc.js)
- 新規
	- Firefox 146 で実装された分割ビュー機能に対応。`browser.tabs.splitView.enabled` を `true` に設定することで有効化可能。
	- 複数のタブをドラッグする際のスタッキング（積み重ね）に対応。Firefox 146 では、`browser.tabs.dragDrop.multiselectStacking` を `true` に設定することで有効化可能。Firefox 145 以下（115 も含む）では、その名で新規真偽値設定の作成が必要ある。
	- `dragStackPreceding` を追加：ドラッグしたタブの前の選択したタブをスタックする。選択したタブの中央をドラッグすると、後続のタブが意図せず前に移動してしまう問題が発生するため、この設定を無効にすることで回避可能。
	- Firefox 115 でピン留め・外すのドラッグ操作をサポート。`disableDragToPinOrUnpin` を `false` に設定すると有効化。
	- `privateBrowsingIconOnNavBar` を追加：プライベートウィンドウアイコンをナビゲーションツールバーに移動。Firefox 115 では非対応。`tabsAtBottom` が有効な場合は強制的に有効化される。
- 変更
	- Firefox の元のデザインに従い、`tabsAtBottom` が有効な場合、`spaceAfterTabs`、`spaceAfterTabsOnMaximizedWindow`、`spaceBeforeTabs`、および `spaceBeforeTabsOnMaximizedWindow` がナビゲーションツールバーの端のスペースに影響するようになった。
	- Firefox の元のデザインに従い、Firefox 143 以降では、`gapAfterPinned` の既定値が `0` になる。
- 改善
	- タブを閉じる際やタブグループを折りたたむ際のタブサイズ固定の挙動を改良。
	- 特定のシナリオにおいて、アイテムを段端へドラッグする際の困難を回避するために、ドラッグ動作を改良。
	- レイアウトの不具合を防ぐために、「新しいタブ」ボタンのサイズを固定。
	- Firefox 147 に対応。
	- スクロール中はグループのホバープレビューパネル（hover preview panel）を非表示。
	- `toolkit.tabbox.switchByScrolling` に対応。
- 修正
	- グループを折りたたむ際に、ホバープレビューパネルが誤って表示される場合があった。
	- グループを展開してタブバーがスクロールし始めると、スクロールが滑らかじゃなかった。
	- バージョン 3.5 から、ドロップインジケーター付きのドラッグ＆ドロップのアニメーションが欠落。
	- 水平スクロールホイールを使用した後、タブバーがスクロールできなくなった。
	- `pinnedTabsFlexWidth` が有効な場合、オーディオボタンはピン留めされたタブで一貫した外観を持っていなかった。
	- UI 密度をタッチに設定した際の最小タブ幅の不正とレイアウトの不具合。
	- いろんな軽微なバグや不具合。

<details>
<summary>軽微な更新</summary><p></p>

[**バージョン 3.6.1.1**](https://github.com/Merci-chao/userChrome.js/raw/c78381b0d0d5d8c95cc881021d1329f907bec051/MultiTabRows@Merci.chao.uc.js)
- バグ修正：バージョン 3.6.0.1 以降で発生した、段数を減らした際にタブサイズが予期せず解除された問題。

</details>

[**バージョン 3.6.1**](https://github.com/Merci-chao/userChrome.js/raw/0fc2766a8e4df89944cb82088fcb2b4e69c5ccea/MultiTabRows@Merci.chao.uc.js)
- `autoCollapse` の更新：
	- タブバーは現在のウィンドウに対してのみ展開されるようになった。
	- アドレスバーにフォーカスがある場合、タブバーが展開されないようにする。
	- クリックまたは `Esc` キーを押すことで、まれにタブバーが折りたたまれない場合でも折りたたむようになった。
	- バグ修正：一段しかない状態でドラッグすると発生する問題。
	- バグ修正：タブバー展開時にグループ線の一部が消える問題。
- Firefox の軽微な表示バグ [#1995909](https://bugzilla.mozilla.org/show_bug.cgi?id=1995909) を修正。

<details>
<summary>軽微な更新</summary><p></p>

[**バージョン 3.6.0.2**](https://github.com/Merci-chao/userChrome.js/raw/a3399b69e7f91e34f62a1fce4e61515c663d309e/MultiTabRows@Merci.chao.uc.js)
- 前回の軽微な更新で行ったスクロールバー関連のコード変更を一部元に戻す。

[**バージョン 3.6.0.1**](https://github.com/Merci-chao/userChrome.js/raw/6172e2fc2e47088803b839a12c2f05358a736365/MultiTabRows@Merci.chao.uc.js)
- バグ修正：タブを閉じた直後にウィンドウサイズを変更すると、一時的に空の行が表示されることがあった。

</details>

[**バージョン 3.6**](https://github.com/Merci-chao/userChrome.js/raw/f8527bad286d272b7ef74faaf1196c87a13a0329/MultiTabRows@Merci.chao.uc.js)
- `pinnedTabsFlexWidthIndicator` を追加：`pinnedTabsFlexWidth` が有効な場合、ピン留めされたタブにアイコンを表示。
- 更新通知の「チェックを停止」オプションを「スクリプトファイルを直接更新」に変更。
- タブをドラッグして段の端に押し付けることで、別の行の項目とグループ化したり、既存のグループから除外したりする操作の挙動を改良。
- `dragToGroupTabs` が `false` の場合、タブをグループに追加・除外する際のドラッグ挙動を改良。
- ピン留めされたタブが存在し、タブバーがスクロール可能な場合のアニメーションを改良。
- タブを段の端に押し付けながらドラッグする際のアニメーションを改良。
- タブをピン留め・外しようとする際に、ドラッグアニメーションを一時停止。
- このスクリプトによって影響が増幅される Firefox のバグ [#1994643](https://bugzilla.mozilla.org/show_bug.cgi?id=1994643) に対する回避策を適用。
- バグ修正：`pinnedTabsFlexWidth` を有効にした際、ピン留めされたタブにページアイコンがない場合の不具合。
- 軽微な表示上の不具合を修正。

[**バージョン 3.5.2**](https://github.com/Merci-chao/userChrome.js/raw/6e0aeaec8a9deb2275f00d8f2c0d4078543f2384/MultiTabRows@Merci.chao.uc.js)
- バグ修正：タブをドラッグした際、端に押し付けられると意図した位置に移動しない場合があった。

[**バージョン 3.5.1**](https://github.com/Merci-chao/userChrome.js/raw/f8754c538d7912ac4f246594f0e99418753ce49c/MultiTabRows@Merci.chao.uc.js)
- `disableDragToPinOrUnpin` を追加：同じウィンドウにドラッグ＆ドロップによるピン留め・外すの動作を無効化（Firefox 115 では非対応）。公式設定が追加された場合、この設定は削除されるようになる。
- タブのドロップアニメーション中にウィンドウがドラッグされるのを防止。

[**バージョン 3.5**](https://github.com/Merci-chao/userChrome.js/raw/04835a0ae05f8af40aa88b2be69811d3f8d2874d/MultiTabRows@Merci.chao.uc.js)
- Firefox 145 に対応。
- タブを別のウィンドウに移動する際にアニメーションを追加。
- 背景画像なしのテーマで `nativeWindowStyle` が使えるようになった。
- CSS 変数を調整：グループラベルのサイズを制御するために、`#tabbrowser-tabs` に `--group-label-max-width` と `--group-line-padding` を追加。
- メニューがタブと重なっている場合、そこから項目をドラッグすると常にメニューを閉じるようにする。
- バグ修正：`tabsAtBottom` 使用時の背景画像の不具合。
- バグ修正：一部設定が予期せず無効になった。
- バグ修正：タブをドラッグしてピン留め・外す後に不具合が発生。
- バグ修正：タブをドラッグして別のウィンドウにコピーした後に不具合が発生。
- バグ修正：タブグループをウィンドウ外に素早くドラッグした後に不具合が発生。
- 軽微なバグの修正。
- 可読性向上のためコードスタイルを改良。
  
[**バージョン 3.4.2**](https://github.com/Merci-chao/userChrome.js/raw/d81d597c10eecb899817c42e7686eb9dde020fed/MultiTabRows@Merci.chao.uc.js)
- バグ修正：`hidePinnedDropIndicator` を有効にするとタブのドラッグ＆ドロップができなくなった。
- バグ修正：新しく開いたウィンドウでタブが不自然に移動する場合があった。
- バグ修正：タブの閉じるボタンが正しく表示・非表示されない場合があった。
- バグ修正：特殊な状況で発生していた `tabsUnderControlButtons` のレイアウト問題。
- Firefox の旧バージョン（115 を除く）を使用している場合、このスクリプトの更新は通知されなくなる。
 
<details>
<summary>軽微な更新</summary><p></p>

[**バージョン 3.4.1.3**](https://github.com/Merci-chao/userChrome.js/raw/2770e1cd7330b6ad59cddc9184ad1e967b65f7ce/MultiTabRows@Merci.chao.uc.js)
- ドロップインジケーター付きでドラッグ＆ドロップすると、アニメーションが実行されるようになった。

[**バージョン 3.4.1.1**](https://github.com/Merci-chao/userChrome.js/raw/e07d6395a0d8c19e3a3a2cb1772106e7c95c3f99/MultiTabRows@Merci.chao.uc.js)
- バグ修正：タブ以外の項目を固定タブ上にドラッグした際、ドロップインジケーターの位置が誤って表示された。
</details>

[**バージョン 3.4.1**](https://github.com/Merci-chao/userChrome.js/raw/537abb84e34ae05f49fee5934b0ae85ed6f1b89d/MultiTabRows@Merci.chao.uc.js)
- バグ修正：タブバーにタブ以外の項目をドロップすると、不具合が発生。
- バグ修正：`hideEmptyPlaceholderWhenScrolling` がプライベートウィンドウで正常に動作しない場合があった。
- `checkUpdateAutoApply` が `3` に設定されている場合、通知が表示されない軽微な変更や修正の更新も受信するようになった。

[**バージョン 3.4**](https://github.com/Merci-chao/userChrome.js/raw/24a669b235a4ef2eda7ffc2575e73939c68fd28d/MultiTabRows@Merci.chao.uc.js)
- `animateTabMoveMaxCount` を追加：ドラッグされたタブの数がこの値を超えると、ドラッグアニメーションは無効化され、代わりにドロップ位置のインジケーターが表示。最小値：`0`。多数のタブをドラッグした際に動作が重くなる場合は、この値を下げてください。備考：タブグループの一部の操作が使用できない場合があり、最終的なドロップ位置は Firefox のネイティブな挙動によって決まり、特定の状況では期待どおりに動作しない場合がある。
- `hidePinnedDropIndicator` を追加：ピン留めされたタブが存在しない場合に、タブをドラッグしてピン留めに変換できる際に表示されるインジケーターを非表示（Firefox 143 以降に対応）。
- アニメーションの処理を見直して、動作を改良。
- `tabsAtBottom` を `2` にすると、ブックマークツールバーを「新しいタブのみ表示する」に設定していても、タブバーはブックマークツールバーの下に表示。
- `autoCollapse` の改良：右クリックメニューが表示されている間、タブバーは展開されたままになる。
- `autoCollapse` における 2 つの遅延パラメータの既定値を引き上げた。
- バグ修正：タブグループが複数行にまたがる場合、一部の状況下でグループの折りたたみやドラッグ操作がスムーズに動作しないことがあった。
- バグ修正：ドラッグ中に Esc キーを押すと、問題が発生する場合があった。
- バグ修正：Ctrl キーで複数のタブを選択してコピーする操作が、時々うまく機能しなかった（Firefox バグ #1987160）。
- バグ修正：最後のタブをショートカットで閉じると、タブが上にスクロールすることがある問題を修正。
- このスクリプトはポップアップウィンドウには適用されない。
- Firefox 143 と 144 に対応。
- 複数の軽微なバグの修正。

[**バージョン 3.3**](https://github.com/Merci-chao/userChrome.js/raw/2094baff3cc4802583d6b6013d406929f117c67a/MultiTabRows@Merci.chao.uc.js)
- `pinnedTabsFlexWidth` を追加：ピン留めされたタブのサイズを通常のタブと同様に扱う。なお、タブバーがスクロール可能な場合でも位置が固定されなくなる（試験的機能）。
- `checkUpdateAutoApply` を追加：新しいバージョンがある場合にスクリプトファイルを自動更新（上書き）。`0`－無効、`1`－確認する、`2`－常に更新、`3`－常に更新（通知なし）。
- バグ修正：Firefox 142 において、閉じたピン留めされたタブを開きなおすとタブ機能が正常に動作しなくなった。
- 全画面表示に関連する軽微な不具合を修正。
- `nativeWindowStyle` は全画面表示でも有効。
- タブバーサイズのロック動作を改良。
- 軽微な不具合の修正。

[**バージョン 3.2.1**](https://github.com/Merci-chao/userChrome.js/raw/ff2876589433550df6128c3091a1cd51fb17e8b7/MultiTabRows@Merci.chao.uc.js)
- バグ修正：アニメーション中にタブがたまに不自然に揺れる。
- バグ修正：「ドラッグでグループ作成」がたまにうまく動かない。
- バグ修正：前のバージョン以降、開いたグループのドラッグが滑らかでない。
- Firefox 143 に対応。

[**バージョン 3.2**](https://github.com/Merci-chao/userChrome.js/raw/950eb48e30775f8f8656f71ddcc68a88020919b3/MultiTabRows@Merci.chao.uc.js)
- `justifyCenter` を追加：タブを中央揃えにする設定。`0`－無効、`1`－1 段のみの場合、`2`－常に有効。タブが中央揃えされている場合、タブの閉じ方やグループの折りたたみ動作が若干異なる場合がある。
- `scrollButtonsSize` を追加：ドラッグ中のスクロールボタンのサイズ（ピクセル単位）。最小値は `2`、最大値はタブの高さの半分までに制限される。
- Firefox 143 に対応。
- 一部の環境でタブをブックマークツールバーにドロップできない問題を修正。
- その他の不具合修正。

[**バージョン 3.1**](https://github.com/Merci-chao/userChrome.js/raw/9401e40c4c7b7d4ec9338a81750dfb89210f9438/MultiTabRows@Merci.chao.uc.js)
- `autoCollapse` と関連オプションを追加: ホバーしていないときにタブを1行に折りたたむ。Firefox 115 では `layout.css.has-selector.enabled` を有効にする必要がある。（実験的）
- `tabsAtBottom` を追加：タブバーを下部に配置（1: ナビゲーションツールバーの下、2: ブックマークツールバーの下）。Firefox 115 では非対応。
- `hideDragPreview` を追加：タブやグループをドラッグ中にプレビューを非表示。値の例：`0`（常に表示）、`1`（グループのみ）、`2`（タブのみ）、`3`（両方）。
- `animationDuration` を追加：アニメーションの長さ（ミリ秒、`0`～`1000`）。※長すぎるとパフォーマンスに影響する。
- `tabMaxWidth` を追加：タブの最大幅を指定。最小幅は `browser.tabs.tabMinWidth` を使ってください。
- `hideScrollButtonsWhenDragging` を追加：ドラッグ時にスクロールボタンを非表示にする設定。
- タブグループからタブ全体をドラッグする際、ドロップするまではグループを維持。
- Firefox 142 に対応。
- タブを上下端にドラッグしてスクロールする際の不具合を修正。
- `compactControlButtons` は Windows 11 では常に利用可能。
- 一部テーマでの表示崩れを修正。
- その他、軽微なバグ修正。

[**バージョン 3.0**](https://github.com/Merci-chao/userChrome.js/raw/45cbb07d406c1ae9c53c100533836c8c008f60bb/MultiTabRows@Merci.chao.uc.js)
- タブグループに完全対応。
- タブ関連の動作にアニメーションを導入。
- タブを他のタブにドラッグしてグループ化する機能 `dragToGroupTabs` を追加。
- ピン留めやグループ化されたタブのドラッグを滑らかにする `dynamicMoveOverThreshold` を追加。
- Windows のネイティブテーマスタイルをタブバーに表示する `nativeWindowStyle` を追加。
- Firefox 141 対応。
- バグ修正と改良。

[**バージョン 2.6**](https://github.com/Merci-chao/userChrome.js/raw/8482a3baaa85b59ac68fbbd604d98cc36e5480a0/MultiTabRows@Merci.chao.uc.js)
- 音声再生・ミュートなどが行われているタブがある場合のレイアウトの問題を修正。
- UI 密度が「Touch」の場合のレイアウト問題を修正。

[**バージョン 2.5.1**](https://github.com/Merci-chao/userChrome.js/raw/29c6c200b979bde17232b9eb231c0b2cc57b8d69/MultiTabRows@Merci.chao.uc.js)
- 前バージョン以降、タブ以外の要素をタブバーにドロップできないバグを修正。

[**バージョン 2.5**](https://github.com/Merci-chao/userChrome.js/raw/a3a0b4f574821a9c7b85441f15d8e921c8d87e19/MultiTabRows@Merci.chao.uc.js)
- 非連続のタブをドラッグする際の体験を改良。
- バージョンチェック機能を追加。`checkUpdateFrequency` に日数を設定、`checkUpdate` を `0` にすれば無効化可能。

[**バージョン 2.4**](https://github.com/Merci-chao/userChrome.js/raw/39998cf614f7ba2abd0933e72a0628009afd608c/MultiTabRows@Merci.chao.uc.js)
- Firefox 138 対応。
- タブドラッグアニメーションの改良とバグ修正。

[**バージョン 2.3.5.1**](https://github.com/Merci-chao/userChrome.js/raw/bcbd6da374d913b17ccb0a59e4d4179d5ab53839/MultiTabRows@Merci.chao.uc.js)
- Firefox 115 でスクリプトが機能しない不具合を修正。

[**バージョン 2.3.5**](https://github.com/Merci-chao/userChrome.js/raw/1258248ebcfcea275df749bfed7ba3dc1124dc5c/MultiTabRows@Merci.chao.uc.js)
- Firefox 137 対応。

[**バージョン 2.3.4.2**](https://github.com/Merci-chao/userChrome.js/raw/ea0d771e6e4b0bea68ce81b1e59a16c4710fc34a/MultiTabRows@Merci.chao.uc.js)
- 特定条件下でタブを最初の行にドラッグできないバグを修正。

[**バージョン 2.3.3**](https://github.com/Merci-chao/userChrome.js/raw/14387581e5fee5898182738e0e37bc53cec6a025/MultiTabRows@Merci.chao.uc.js)
- ウィンドウが非常に狭くなり、1 行のみ表示可能な状態で発生する複数のバグを修正。

[**バージョン 2.3.2.3**](https://github.com/Merci-chao/userChrome.js/raw/636331c8b2b31f3688c96f5dcba197b0bea599e9/MultiTabRows@Merci.chao.uc.js)
- Firefox 136 対応。

[**バージョン 2.3.1**](https://github.com/Merci-chao/userChrome.js/raw/c901f71a1b61851e8d1782184a39b75caefe1572/MultiTabRows@Merci.chao.uc.js)
- ネイティブのタブグループ機能に対応。
- ピン留めされたタブを複数移動しつつスクロールする際の視覚的な不具合を修正。

[**バージョン 2.2**](https://github.com/Merci-chao/userChrome.js/raw/f16a647ba27288eaf6b3aadbed0b5418c1866cbe/MultiTabRows@Merci.chao.uc.js)
- Windows 11 におけるスクロールバーの外観を更新。
- 表示スケーリングが 100% でない場合のレイアウト崩れを修正。
- 特定条件でタブが跳ねるように動くバグを修正。

[**バージョン 2.1.3.1**](https://github.com/Merci-chao/userChrome.js/raw/af7757559d7549297640572070099897bcf87734/MultiTabRows@Merci.chao.uc.js)
- ピン留めされたタブが多数あると発生する跳ねる挙動の不具合を修正。
- `browser.tabs.groups.enabled` が `true` の場合、`tabsUnderControlButtons` が強制的に `0` になる。

[**バージョン 2.1.2**](https://github.com/Merci-chao/userChrome.js/raw/1983caf3eee3844a5d0e0a28e95580ef23d128ff/MultiTabRows@Merci.chao.uc.js)
- バージョン 2.1 以降、「1 行のみ表示」時にタブ前のボタンがクリックできないバグを修正。

[**バージョン 2.1.1**](https://github.com/Merci-chao/userChrome.js/raw/c3f78eee83c336425402eaec9df7e9f8a70508eb/MultiTabRows@Merci.chao.uc.js)
- 特定条件でタブが跳ねるバグを修正。

[**バージョン 2.1**](https://github.com/Merci-chao/userChrome.js/raw/3f24205a522a586451683d49625c42b897df8bba/MultiTabRows@Merci.chao.uc.js)
- タブを閉じる際の挙動を改良。

[**バージョン 2.0.1**](https://github.com/Merci-chao/userChrome.js/raw/4893ce6eac6d5df54af6c0eea51561110249a17d/MultiTabRows@Merci.chao.uc.js)
- 設定変更やテーマ変更を複数ウィンドウで行った際に Firefox がフリーズまたはラグが発生する問題を修正。

[**バージョン 2.0**](https://github.com/Merci-chao/userChrome.js/raw/0ac08cc86ba14d0db05d618163b84892560594f3/MultiTabRows@Merci.chao.uc.js)
- `tabsUnderControlButtons = 2`（既定）を実装。
- 新設定追加：`floatingBackdropClip`, `floatingBackdropBlurriness`, `floatingBackdropOpacity`, `hideEmptyPlaceholderWhenScrolling`
- `scrollbarTrackColor`, `scrollbarThumbColor` の既定値を `auto` に変更。
- 設定が即時適用されるように改良。
- タブのスクロール体験を向上。
- Firefox 134 対応。
- 多数の改良およびバグ修正。

[**バージョン 1.0**](https://github.com/Merci-chao/userChrome.js/raw/6156d334bffb877a85d8561bb401c620d3209304/MultiTabRows@Merci.chao.uc.js)
- 初期リリース。
  
</details>

## トラブルシューティング
スクリプトが正常に動作しない場合、次を確認してください：

1. 最新版の Firefox を使用しているか確認：
   - Firefox メニュー (☰) をクリック；
   - 「ヘルプと報告 → Firefox について」を選択；
   - バージョン番号が[最新版](https://www.firefox.com/firefox/releasenotes)と一致しているか確認。
   - 一致していなければ[最新版をインストール](https://www.firefox.com/download)。

2. 最新版のスクリプトローダーを使用しており、正常に動作しているか確認：
   - 不明なら[インストール手順](#インストール手順)に従って最新版をインストール／再インストール。
   - どのローダーを使っているか分からない場合は、好みのものを選んで上書きインストール。

3. 最新版の Multi Tab Rows を使用しており、正しく導入されているか確認：
   - about:config を開き、`userChromeJS.multiTabRows@Merci.chao.currentVersion` を検索；
   - バージョン番号が[最新版](#変更履歴)と一致しているか確認。
   - 一致していなければ[最新スクリプト](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/MultiTabRows@Merci.chao.uc.js)に更新（右クリックして保存）；

4. 競合を確認：
   - 全て更新しても直せない場合は、[新しい Firefox プロファイル](https://support.mozilla.org/kb/profile-manager-create-and-remove-firefox-profiles)にスクリプトローダーとスクリプトをインストール。
   - 新しいプロファイルで正常に動作する場合は、`*.uc.js` や `userChrome.css` のスタイルが原因か確認。
   <p>📝 使用する OS の設定によっては、ファイル拡張子が既定で非表示になっている場合がある。例えば、<code>*.uc.js</code> や <code>userChrome.css</code> は <code>*.uc</code> や <code>userChrome</code> とのみ表示される。ファイルを右クリックして「プロパティ」を選択することで、ファイルの種類と拡張子を確認できる。</p>

5. まだ正常に動作しない場合：
   - 新しいプロファイルで問題のスクリーン録画（推奨）またはスクリーンショットを取り、再現手順を[こちら](https://github.com/Merci-chao/userChrome.js/discussions/new?category=q-a)に提供（日本語で OK）。

## 対応しない互換性問題
- 他のタブ関連スクリプト、スタイル、旧式拡張（例：Tab Mix Plus）
- Firefox Nightly
- Firefox の過去バージョン（ESR 版を除く）
- Firefox をベースとしたその他の派生ブラウザー
- 垂直タブ（当然）

---

# [History Submenus II](https://github.com/Merci-chao/userChrome.js/blob/main/HistorySubmenus2@Merci.chao.uc.js)
履歴メニューに、前日分の履歴を表示するサブメニューを追加。  
[アドオンページ（ウェブアーカイブ）](https://web.archive.org/web/20181102024750/https://addons.mozilla.org/en-US/firefox/addon/history-submenus-2/)

![screenshot](https://web.archive.org/web/20181007203210if_/https://addons.cdn.mozilla.net/user-media/previews/full/134/134638.png?modified=1530208752)
![screenshot](https://web.archive.org/web/20181007203207if_/https://addons.cdn.mozilla.net/user-media/previews/full/63/63969.png?modified=1530208752)

## 設定
設定パネルは存在しない。about:config を開いて `extensions.HistorySubmenus2@Merci.chao.` で始まる項目を検索してください。

| 設定項目 | 説明 |
| --- | --- |
| `checkUpdate` | Firefox 起動時や新しいウィンドウを開くたびにスクリプトの新バージョンを確認する。`0` で無効、`1` 以上で有効。値は最後に確認した時刻で更新される。<br><b>💡 有効化を強く推奨。古いスクリプトは新しい Firefox では正常に動作しない可能性がある。</b> |
| `checkUpdateAutoApply` | 新しいバージョンがある場合にスクリプトファイルを自動更新（上書き）：<ul><li>`1`－無効</li><li>`2`－有効</li><li>`3`－有効（通知なし）</li></ul> |
| `checkUpdateFrequency` | 新バージョンの確認頻度（日単位）。最小値は `1`。 |
| `dateFormat` | サブメニューの名前に使用する日付のフォーマット。 |
| `historyCount` | 履歴メニュー内に直接表示される項目数。 |
| `submenuCount` | 履歴サブメニューの数。 |

## 変更履歴
📥 [最新版をダウンロード](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/HistorySubmenus2@Merci.chao.uc.js)（右クリックして保存）

[**バージョン 2026-12-30**](https://github.com/Merci-chao/userChrome.js/raw/f4f30c448f01eea1d666082debbc30a43626aaa5/HistorySubmenus2%40Merci.chao.uc.js)
- イシュー [#20](https://github.com/Merci-chao/userChrome.js/issues/20) を修正。

[**バージョン 2026-12-09**](https://github.com/Merci-chao/userChrome.js/raw/fb2610f1a2c74b171100c519f56c33199a5fa544/HistorySubmenus2%40Merci.chao.uc.js)
- Firefox 164 への更新。

[**バージョン 2026-05-06**](https://github.com/Merci-chao/userChrome.js/raw/a6c1cf1ca95ad2535edac611efdef41a78adeaa3/HistorySubmenus2%40Merci.chao.uc.js)
- 設定の変更が即時に反映されるようになった。
- `security.allow_unsafe_dangerous_privileged_evil_eval` が有効化されていることに依存しなくなった。他のスクリプトで必要ない場合は、`false` にリセットしてください。

[**バージョン 2026-05-04-1**](https://github.com/Merci-chao/userChrome.js/raw/f2f62fafc822d003c21e826a8cd6f314735154cd/HistorySubmenus2%40Merci.chao.uc.js)
- Firefox 152 への更新。

[**バージョン 2026-05-04**](https://github.com/Merci-chao/userChrome.js/raw/ed561f60c44227f176847cb224f5f08bf71c5bb5/HistorySubmenus2%40Merci.chao.uc.js)
- 一部のスクリプトローダーとの互換性を改善。

[**バージョン 2025-08-14**](https://github.com/Merci-chao/userChrome.js/raw/ed74f043645ef8c91211aaf5f593ee2bc536fe0d/HistorySubmenus2%40Merci.chao.uc.js)
- Firefox 143 に対応。
- バージョンチェック機能を追加。

---

# [Page Title in URL Bar](https://github.com/Merci-chao/userChrome.js/blob/main/PageTitle@Merci.chao.uc.js)
アドレスバーにページタイトルを表示。  
[アドオンページ（ウェブアーカイブ）](https://web.archive.org/web/20181101232504/https://addons.mozilla.org/en-US/firefox/addon/page-title/)

![screenshot](https://web.archive.org/web/20181009205610if_/https://addons.cdn.mozilla.net/user-media/previews/full/165/165890.png?modified=1530208887)

## 設定
about:config を開き、`extensions.PageTitle@Merci.chao.` で始まる設定項目を検索してください。

🔔 設定は新しいウィンドウに適用される。

| 設定項目 | 説明 |
| --- | --- |
| `checkUpdate` | Firefox 起動時や新しいウィンドウを開くたびにスクリプトの新バージョンを確認する。`0` で無効、`1` 以上で有効。値は最後に確認した時刻で更新される。<br><b>💡 有効化を強く推奨。古いスクリプトは新しい Firefox では正常に動作しない可能性がある。</b> |
| `checkUpdateAutoApply` | 新しいバージョンがある場合にスクリプトファイルを自動更新（上書き）：<ul><li>`1`－無効</li><li>`2`－有効</li><li>`3`－有効（通知なし）</li></ul> |
| `checkUpdateFrequency` | 新バージョンの確認頻度（日単位）。最小値は `1`。 |
| `decodeHashAndSearch` | ハッシュやクエリ部分をデコード表示。例: `/index.html#hello%20world` → `/index.html#hello world` |
| `formattingEnabled` | ドメインをハイライト表示（`showDomain` が `false` の場合のみ有効）。 |
| `hideWww` | `www` サブドメインを非表示。 |
| `highlightIdentityBox` | ドメイン表示部分（Identity Box）に背景色を追加（`showDomain` が `true` の場合のみ有効）。 |
| `showDomain` | 鍵アイコンの近くにドメインを表示。 |
| `showSubTitle` | ページタイトルの後に URL のパス部分を表示。 |
| `showUnicodeDomain` | ドメインのユニコード文字を表示。 |
| `showUriOnHover` | マウスホバー時に一時的に URL を表示。 |

## 変更履歴
📥 [最新版をダウンロード](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/PageTitle@Merci.chao.uc.js)（右クリックして保存）

[**バージョン 2026-12-09**](https://github.com/Merci-chao/userChrome.js/raw/0ae6fa2733fab329129612ad7c3e1df0881624b4/PageTitle%40Merci.chao.uc.js)
- Firefox 164 への更新。

[**バージョン 2026-10-14**](https://github.com/Merci-chao/userChrome.js/raw/b7686f9bfbbcd3cc45d507e76203a26a9a2f5c0a/PageTitle%40Merci.chao.uc.js)
- Firefox 160 への更新。

[**バージョン 2026-09-07**](https://github.com/Merci-chao/userChrome.js/raw/c9d0de72354e98e43c0799ad3a5cc3a63119e194/PageTitle%40Merci.chao.uc.js)
- 検索バーを誤ってターゲットにしてしまうバグを修正。

[**バージョン 2026-07-14**](https://github.com/Merci-chao/userChrome.js/raw/3d653904e81287d5123e2a8a7ef3c64f9df9a587/PageTitle%40Merci.chao.uc.js)
- Firefox 154 への更新。
- テキストの角が切り取られてしまう不具合を修正。

[**バージョン 2026-06-17**](https://github.com/Merci-chao/userChrome.js/raw/47d3a4b9c2cbfc539be1112c5d623068b585978b/PageTitle%40Merci.chao.uc.js)
- Firefox 153 への更新。

[**バージョン 2026-05-04-1**](https://github.com/Merci-chao/userChrome.js/raw/e17abacd2975c2b71b912702f69112c206fdb92f/PageTitle%40Merci.chao.uc.js)
- Firefox 152 への更新。

[**バージョン 2026-05-04**](https://github.com/Merci-chao/userChrome.js/raw/9a0ee009101ca89dd15188677e51731e7bff79f5/PageTitle%40Merci.chao.uc.js)
- 一部のスクリプトローダーとの互換性を改善。

[**バージョン 2026-04-16**](https://github.com/Merci-chao/userChrome.js/raw/1d73ef36bd4e4ca88f5106560d66b752ea45bf29/PageTitle%40Merci.chao.uc.js)
- Firefox 151 への更新。

[**バージョン 2026-01-09**](https://github.com/Merci-chao/userChrome.js/raw/cff7e5f0cc0f930ee3216790876fe8b8da827321/PageTitle%40Merci.chao.uc.js)
- Trust Panel によって軽微なレイアウトの問題を修正。

[**バージョン 2025-12-16**](https://github.com/Merci-chao/userChrome.js/raw/0a74ea21813d6fb5aa4c24b583c5850ad3fad64c/PageTitle%40Merci.chao.uc.js)
- `showUnicodeDomain` を追加：ドメインのユニコード文字を表示。

[**バージョン 2025-12-12**](https://github.com/Merci-chao/userChrome.js/raw/dfcd52a73eb79e9e9a7db2b5d2a25872d4c736e7/PageTitle%40Merci.chao.uc.js)
- Trust Panel 機能をサポート。
- アップデートチェック機能を更新。
- `checkUpdateAutoApply` を追加：新しいバージョンがある場合にスクリプトファイルを自動更新（上書き）、`1`－無効、`2`－有効、`3`－有効（通知なし）。

[**バージョン 2025-11-28**](https://github.com/Merci-chao/userChrome.js/raw/6d6b2481f653efee2432134088713fc70729bf81/PageTitle%40Merci.chao.uc.js)
- Firefox 147 に対応。

[**バージョン 2025-11-16-01**](https://github.com/Merci-chao/userChrome.js/raw/1a5106bb79819ce02b7b23d58e1e1cff8ace156e/PageTitle%40Merci.chao.uc.js)
- Firefox 147 に対応。

[**バージョン 2025-09-09**](https://github.com/Merci-chao/userChrome.js/raw/cb188806fef8b365d8761ad2609a59055ac885e6/PageTitle%40Merci.chao.uc.js)
- バージョンチェック機能を追加。

---

# [Semi-Full Screen / ツールバー自動隠し](https://github.com/Merci-chao/userChrome.js/blob/main/SemiFullScreen@Merci.chao.uc.js)
タスクバーを残したまま全画面表示をしたり、最大化されていない状態でツールバーを非表示にする。
[アドオンページ（ウェブアーカイブ）](https://web.archive.org/web/20181102230042/https://addons.mozilla.org/en-US/firefox/addon/semi-full-screen/)

🚨 **この Semi-Full Screen のバージョンは macOS と Ubuntu（Linux）では未検証である。バグがあり、または動作しない可能性がある。**

![screenshot](https://web.archive.org/web/20181013030904if_/https://addons.cdn.mozilla.net/user-media/previews/full/173/173740.png?modified=1530209326)

## ホットキー

| ホットキー<br>（`⤢`－「全画面表示」ボタン） | 機能 |
| --- | --- |
| `F11` または `⤢` | ツールバーを非表示にしてピクチャインピクチャモードに移行。 |
| `Ctrl`+`F11` または `Ctrl`+`⤢` | ウィンドウを最大化して Semi-Full Screen モードに移行。タスクバーやサイドバーは表示されたまま。 |
| `Shift`+`F11` または `Shift`+`⤢` | 通常の全画面表示モードに移行。 |

## 設定
about:config を開き、`extensions.SemiFullScreen@Merci.chao.` で始まる設定項目を検索してください。

🔔 設定は新しいウィンドウに適用される。

| 設定項目 | 説明 |
| --- | --- |
| `autoHideToolbarDelay` | マウスがウィンドウ端から外れ、ウィンドウ内に戻らなかった場合に、ツールバーを自動的に非表示にするまでの遅延時間（ミリ秒）。 |
| `checkUpdate` | Firefox 起動時や新しいウィンドウを開くたびにスクリプトの新バージョンを確認する。`0` で無効、`1` 以上で有効。値は最後に確認した時刻で更新される。<br><b>💡 有効化を強く推奨。古いスクリプトは新しい Firefox では正常に動作しない可能性がある。</b> |
| `checkUpdateAutoApply` | 新しいバージョンがある場合にスクリプトファイルを自動更新（上書き）：<ul><li>`1`－無効</li><li>`2`－有効</li><li>`3`－有効（通知なし）</li></ul> |
| `checkUpdateFrequency` | 新バージョンの確認頻度（日単位）。最小値は `1`。 |
| `reverse` | `F11` で Semi-Full Screen、`Ctrl + F11` でピクチャインピクチャモードに切り替え。 |

## 変更履歴
📥 [最新版をダウンロード](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/SemiFullScreen@Merci.chao.uc.js)（右クリックして保存）

**バージョン 2026-12-09**
- Firefox 164 への更新。

**バージョン 2026-07-15**
- Firefox 154 への更新。

**バージョン 2026-05-04**
- 一部のスクリプトローダーとの互換性を改善。

**バージョン 2025-08-24**
- Windows 7/8 で欠けていたウィンドウ枠を復元。
- `autoHideToolbarDelay` を追加：マウスがウィンドウ端から外れ、ウィンドウ内に戻らなかった場合に、ツールバーを自動的に非表示にするまでの遅延時間（ミリ秒）。

**バージョン 2025-08-20**
- タブバー非表示モードでドラッグ用スペースが隠されない。

**バージョン 2025-08-16**
- タブバーの意図しないスペースを修正。
- バージョンチェック機能を追加。

---

# [Float Toolbars in Full Screen](https://github.com/Merci-chao/userChrome.js/blob/main/FloatToolbarsInFullScreen@Merci.chao.uc.js)
全画面表示モードで、ツールバーをページの上にフロートさせ、表示・非表示のたびにページが跳ねるのを防ぐ。  
[アドオンページ（ウェブアーカイブ）](https://web.archive.org/web/20181017035437/https://addons.mozilla.org/en-US/firefox/addon/float-toolbars-in-full-screen/)

**注意: このバージョンは macOS および Ubuntu（Linux）では未検証である。動作に不具合があるか、まったく動作しない可能性があります。**

![screenshot](https://web.archive.org/web/20181012014653if_/https://addons.cdn.mozilla.net/user-media/previews/full/180/180636.png?modified=1530209532)

## 設定
about:config を開いて `extensions.FloatToolbarsInFullScreen@Merci.chao.` で始まる項目を検索してください。

🔔 設定は新しいウィンドウに適用される。

| 設定項目 | 説明 |
| --- | --- |
| `checkUpdate` | Firefox 起動時や新しいウィンドウを開くたびにスクリプトの新バージョンを確認する。`0` で無効、`1` 以上で有効。値は最後に確認した時刻で更新される。<br><b>💡 有効化を強く推奨。古いスクリプトは新しい Firefox では正常に動作しない可能性がある。</b> |
| `checkUpdateAutoApply` | 新しいバージョンがある場合にスクリプトファイルを自動更新（上書き）：<ul><li>`1`－無効</li><li>`2`－有効</li><li>`3`－有効（通知なし）</li></ul> |
| `checkUpdateFrequency` | 新バージョンの確認頻度（日単位）。最小値は `1`。 |

## 変更履歴
📥 [最新版をダウンロード](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/FloatToolbarsInFullScreen@Merci.chao.uc.js)（右クリックして保存）

**バージョン 2026-12-09**
- Firefox 164 への更新。

**バージョン 2026-10-05**
- Nova への更新。

**バージョン 2026-07-29**
- 修正
	- Firefox メニューから全画面表示モードを終了できなかった。
	- Nova を有効にした際にテーマ背景画像が欠落していた。
	- カーソルがブラウザコンテンツ上にあるとき、ツールバーが非表示にならない場合があった。

**バージョン 2026-05-04**
- 一部のスクリプトローダーとの互換性を改善。

**バージョン 2025-08-16**
- タブバーが全画面表示時にネイティブのウィンドウスタイルで表示。
- バージョンチェック機能を追加。

---

# [undoCloseTab.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/undoCloseTab.uc.js)
タブバーの右クリックメニューに「閉じたタブを元に戻す」「最近閉じたタブ」「最近閉じたウィンドウ」「以前のセッションを復元」などの項目を表示。

---

# [lockBookmarksDefaultLocation.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/lockBookmarksDefaultLocation.uc.js)
新しく追加したブックマークの場所を設定して固定し、Firefox に変えられないようにする。

このスクリプトを適用する前に、アドレスバーのスターボタンをクリックして新しいブックマークを作成し、フォルダーを既定の保存先として設定してください。

---

# [restart-button.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/restart-button.uc.js)
アプリケーションメニューの「終了」ボタンを中クリックすると Firefox を再起動。

---

# [autoTitleBar@Merci.chao.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/autoTitleBar%40Merci.chao.uc.js)
ウィンドウの上端にカーソルが到達したときにタイトルバーを表示し、ページコンテンツ上にカーソルがある間は非表示にします。

---

# [showScrollbarInMenus.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/showScrollbarInMenus.uc.js)
長いメニュー（ブックマークメニューなど）にスクロールバーを表示し、上下の矢印による移動を置き換える。

---

# [BookmarksMenuItemIconClickable@Merci.chao.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/showScrollbarInMenus.uc.js)
ブックマークメニューとブックマークツールバー内のブックマークアイコンをクリックすると、新しいタブで開き、メニューは開いたままになる。
