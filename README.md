**🌐 [日本語版紹介](README.jp.md)**
 
---

💡🐞 You're welcome to post your suggestions and bug reports [here](https://github.com/Merci-chao/userChrome.js/discussions/new/choose). Including a screen recording or screenshot is strongly recommended. 

---

# [Multi Tab Rows](https://github.com/Merci-chao/userChrome.js/blob/main/MultiTabRows@Merci.chao.uc.js)
Make Firefox support multiple rows of tabs.

![screenshot](https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/preview.png)

## Introduction

Check out the [introduction page](https://merci-chao.github.io/userChrome.js/multitabrows/en/) to explore the highlights with screenshots and detailed descriptions.

## Compatibility
- Firefox 161 - 163, ESR (115, 153)

- Windows, macOS, Ubuntu

- Supports general *userChrome.js* script loaders, such as:
	- [*onemen/firefox-scripts*](https://onemen.github.io/firefox-scripts)
	- [*MrOtherGuy/fx-autoconfig*](https://github.com/MrOtherGuy/fx-autoconfig)
 	- [*alice0775/userChrome.js*](https://github.com/alice0775/userChrome.js)
 	- [*BSTweaker/UserChromeJS*](https://bitbucket.org/BSTweaker/userchromejs/src/master/loader/)
 	- [*Endor8/userChrome.js*](https://github.com/Endor8/userChrome.js)

## Cautions
**🚨 Please read the following notes carefully before using this script:**
- **Incompatibility**
  
  This script is developed for Windows 7 through 11 and has been tested on macOS 27 and Ubuntu 26 (Linux). Other Firefox derivatives, the rapidly changing Nightly channel, and older non-ESR versions are not supported.

- **Potential Conflicts**
  
  Since this script contains many sensitive layout calculations designed for native Firefox, any tab-related legacy extensions (e.g. *Tab Mix Plus*), user scripts (`*.uc.js`) or customized styles (`userChrome.css`) can cause weird glitches and bugs.
  
  ⚠️ Please follow the installation steps below carefully.

- **Use at Your Own Risk**
  
  This is an unofficial and complex script maintained solely by me. It may contain unforeseen bugs, and if unexpected issues occur, restarting Firefox may be required. In extreme cases — especially when using an outdated version of the script with a newly updated Firefox — the browser may become unusable, potentially resulting in the permanent loss of your previous browsing session. You may need to disable the script in such situations. Please use this script only if you are capable of and prepared to handle these risks.

- **Complex & Hard to Modify**

  This script is more like a meticulous tab extension than a simple multi-row tweak. It consolidates thousands of lines of logic and styling into a single file, yet remains as manageable as a typical script. It is a hardcore implementation built with perfection and performance in mind. The number of lines is never a concern during development — just as *Tab Mix Plus* could never be achieved with only a few hundred lines of half-baked code. However, if you prefer something simple and fully understandable in coding — providing a stronger sense of safety and allowing you to easily make changes at will — this may not be your favorite choice.

- **Security Warning**

  Always use scripts and files from sources you trust. Malicious code can cause severe damage, such as corrupting your files, hacking into your accounts, or stealing sensitive information like bank and credit card details — and all of this can happen without you even noticing.

## Installation

<details>
	<summary>🚀 Quick Guide (TL;DR, no BS)</summary>
	<ol>
		<li>
			<p>Remove the following (ignore if unfamiliar):</p>
			<ul>
				<li><code>userChrome.css</code> (likely conflicts)</li>
				<li>
					<p>Multi-row tabs scripts/extensions</p>
					<details>
						<summary>Examples</summary>
						<p></p>
						<ul>
							<li><em>MultiRowTabLiteforFx.uc.js</em></li>
							<li><em>MultiRowTab-scrollable.uc.js</em></li>
							<li><em>MultiRowNew@Fu.uc.js</em></li>
							<li><em>TabMoveOnly.uc.js</em></li>
							<li><em>Tab Mix Plus</em></li>
						</ul>
					</details>
				</li>
			</ul>
		</li>
		<li>
			<p>Install <code>userChrome.js</code> (skip if already installed);</p>
			<details>
				<summary>How to Install</summary>
				<ol>
					<li>
						<p>Download and run the installer with Firefox running:</p>
						<ul>
							<li>Windows — <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_win.exe"><code>installer_win.exe</code></a></li>
							<li>macOS — <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_mac"><code>installer_mac</code></a></li>
							<li>Linux — <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_linux"><code>installer_linux</code></a></li>
							<li>Linux ARM64 — <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_linux_aarch64"><code>installer_linux_aarch64</code></a></li>
						</ul>
					</li>
					<li>
						<p>In the page that pops up in Firefox, select the 2 items and click <em>Install / Update</em>:</p>
						<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/firefox-scripts-installer-no-restart.png">
					</li>
				</ol>
			</details>
		</li>
		<li>
			<p>Right-click and save the <a href="https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/MultiTabRows@Merci.chao.uc.js">script file</a> into the <code>chrome</code> folder;</p>
			<details>
				<summary>Where is <code>chrome</code></summary>
				<p></p>
				<ol>
					<li><p>Type <code>about:support</code> in the address bar and press <code>Enter</code>;</li>
					<li><p>Under <em>Profile Folder</em>, click <em>Open Folder</em> to access it;</li>
					<li><p>Create a folder named <em>chrome</em> in the opened folder.</p></li>
				</ol>
			</details>
		</li>
		<li>
			<p>Restart Firefox and you're done!</p>
		</li>
	</ol>
	<p>🛟 Stuck? Check out the detailed steps below and give it another shot.</p>
</details>
<details>
	<summary>📖 Detailed Steps (Recommended)</summary>
	<ol>
		<li><p>Ensure you are using a Firefox version listed in the <a href="#compatibility">compatibility list</a> above. Other Firefox versions and systems may potentially not be supported.</p></li>
		<li>
			<p>Install the script loader (<em>userChrome.js</em>). Skip to step 3 if you already have one in use. There are several script loaders available:</p>
			<ul>
				<li>
					<p><a href="https://onemen.github.io/firefox-scripts"><em>onemen/firefox-scripts</em></a> (with installer and updater developed with vibe-coding)</p>
					<details>
						<summary>Installation Steps (Installer)</summary>
						<p></p>
						<p>📝 These steps are provided as a simple reference. For complete and accurate instructions, please consult the official page above.</p>
						<ol>
							<li>
								<p>Download the installer for your OS from the <a href="https://github.com/onemen/firefox-scripts/releases/tag/latest">official page</a> or from the direct links below:</p>
								<ul>
									<li>Windows — <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_win.exe"><code>installer_win.exe</code></a></li>
									<li>macOS — <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_mac"><code>installer_mac</code></a></li>
									<li>Linux — <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_linux"><code>installer_linux</code></a></li>
									<li>Linux ARM64 — <a href="https://github.com/onemen/firefox-scripts/releases/latest/download/installer_linux_aarch64"><code>installer_linux_aarch64</code></a></li>
								</ul>
							</li>
							<li><p>Run the installer while Firefox is running.</p></li>
							<li>
								<p>In the installation page shown in Firefox, install the required components (admin rights may be needed):</p>
								<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/firefox-scripts-installer.png">
							</li>
							<li>
								<p>Verify that the installation works properly:</p>
								<ul>
									<li>Paste <code>chrome://firefox-scripts/content/ui/updater.html</code> into the address bar and press <code>Enter</code>.</li>
									<li>Confirm that the page is displayed and all items are green in state.</li>
								</ul>
							</li>
							<li>
								<p>When an update is released, update the components in the updater page shown in Firefox:</p>
								<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/firefox-scripts-updater.png">
							</li>
						</ol>
					</details>
					<details>
						<summary>Installation Steps (Manual)</summary>
						<p></p>
						<p>📝 These steps are provided as a simple reference. For complete and accurate instructions, please consult the official page above.</p>
						<ol>
							<li>
								<p>Get the source files needed for setup from the <a href="https://github.com/onemen/firefox-scripts/releases/tag/latest">official page</a>, or from the following direct links:</p>
								<ul>
									<li><a href="https://github.com/onemen/firefox-scripts/releases/latest/download/fx-folder.zip"><code>fx-folder.zip</code></a></li>
									<li><a href="https://github.com/onemen/firefox-scripts/releases/latest/download/utils.zip"><code>utils.zip</code></a></li>
								</ul>
							</li>
							<li>
								<p>Type <code>about:support</code> in the address bar and press <code>Enter</code> to open the <em>Troubleshooting Information</em> page, locate the program folder and the profile folder:</p>
								<ul>
									<li>
										<p>Under <em>Application Binary</em>, find the path of the program folder. For example:</p>
										<ul>
											<li>Windows — <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS — <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux — <code>/opt/firefox</code> or <code>/usr/lib/firefox</code> (use <code>/etc/firefox</code> instead if the path starts with <code>/snap/firefox</code>, and create the folder if it does not exist)</li>
										</ul>
									</li>
									<li><p>Under <em>Profile Folder</em>, click <em>Open Folder</em> to access it.</p></li>
								</ul>
							</li>
							<li>
								<p>Extract the required files into the correct folders:</p>
								<ul>
									<li>Open the <code>fx-folder.zip</code> file and from the <code>fx-folder</code> folder, extract the <code>config.js</code> file and the <code>defaults</code> folder directly into the program folder (admin rights may be needed).</li>
									<li>Create the <code>chrome</code> folder in the profile folder if it does not exist.</li>
									<li>Create the <code>utils</code> folder in the <code>chrome</code> folder if it does not exist.</li>
									<li>Open the <code>utils.zip</code> file, extract all files directly into the <code>utils</code> folder.</li>
								</ul>
							</li>
							<li><p>Click the <em>Clear startup cache…</em> button at the top right of <em>about:support</em> to restart Firefox.</p></li>
							<li>
								<p>Verify that the installation works properly:</p>
								<ul>
									<li>
										<p>Type <code>about:config</code> in the address bar and press <code>Enter</code> to open the <em>Advanced Preferences</em> page, search for <code>extensions.firefox-scripts.lastScriptsCheckDate</code> and verify that the preference exists.</p>
									</li>
								</ul>
							</li>
							<li>
								<p>When an update is released, update the components in the updater page shown in Firefox:</p>
								<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/firefox-scripts-updater.png">
							</li>
						</ol>
					</details>
				</li>
				<li>
					<p><a href="https://github.com/MrOtherGuy/fx-autoconfig"><em>MrOtherGuy/fx-autoconfig</em></a> (with update-checking feature)</p>
					<details>
						<summary>Installation Steps</summary>
						<p></p>
						<p>📝 These steps are provided as a simple reference. For complete and accurate instructions, please consult the official page above.</p>
						<ol>
							<li>
								<p>Get the <code>fx-autoconfig-master.zip</code> file from the <a href="https://github.com/MrOtherGuy/fx-autoconfig/archive/refs/heads/master.zip">direct link</a>, or from the <a href="https://github.com/MrOtherGuy/fx-autoconfig">official page</a>:</p>
								<ul>
									<li>Click the green <em>Code</em> button.</li>
									<li>Select <em>Download ZIP</em>.</li>
								</ul>
							</li>
							<li>
								<p>Type <code>about:support</code> in the address bar and press <code>Enter</code> to open the <em>Troubleshooting Information</em> page, locate the program folder and the profile folder:</p>
								<ul>
									<li>
										<p>Under <em>Application Binary</em>, find the path of the program folder. For example:</p>
										<ul>
											<li>Windows — <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS — <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux — <code>/opt/firefox</code> or <code>/usr/lib/firefox</code> (use <code>/etc/firefox</code> instead if the path starts with <code>/snap/firefox</code>, and create the folder if it does not exist)</li>
										</ul>
									</li>
									<li><p>Under <em>Profile Folder</em>, click <em>Open Folder</em> to access it.</p></li>
								</ul>
							</li>
							<li>
								<p>Extract the <code>fx-autoconfig-master.zip</code> file and place the contents into the correct folders:</p>
								<ul>
									<li>From the <code>fx-autoconfig-master\program</code> folder, place the <code>config.js</code> file and the <code>defaults</code> folder directly into the program folder (admin rights may be needed).</li>
									<li>From the <code>fx-autoconfig-master\profile</code> folder, place the <code>chrome</code> folder directly into the profile folder.</li>
								</ul>
							</li>
							<li>
								<p>If you already have scripts in use:</p>
								<ul>
									<li>Option A: Move all <code>*.uc.js</code> files from the <code>chrome</code> folder into the <code>chrome\JS</code> sub-folder.</li>
									<li>Option B: Edit the <code>chrome\utils\chrome.manifest</code> file and change <code>content userscripts <mark>../JS/</mark></code> to <code>content userscripts <mark>../</mark></code>. This will load scripts directly from the <code>chrome</code> folder.</li>
								</ul>
							</li>
							<li><p>Click the <em>Clear startup cache…</em> button at the top right of <em>about:support</em> to restart Firefox.</p></li>
							<li>
								<p>Verify that the installation works properly:</p>
								<ul>
									<li>Check that a new menu item <em>userScripts</em> appears under the <em>Tools</em> menu (<code>Alt</code>+<code>T</code>).</li>
								</ul>
							</li>
							<li>
								<p>Additionally, enable the automatic update checking feature:</p>
								<ul>
									<li>Type <code>about:config</code> in the address bar and press <code>Enter</code> to open the <em>Advanced Preferences</em> page, paste <code>userChromeJS.updates.update-check.enabled</code> into the search box, and click the Add button (✚) to create a boolean preference set to <code>true</code>.</li>
								</ul>
							</li>
						</ol>
					</details>
				</li>
				<li>
					<p><a href="https://github.com/alice0775/userChrome.js"><em>alice0775/userChrome.js</em></a></p>
					<details>
						<summary>Installation Steps</summary>
						<p></p>
						<p>📝 These steps are provided as a simple reference. For complete and accurate instructions, please consult the official page above (Japanese).</p>
						<ol>
							<li>
								<p>Type <code>about:support</code> in the address bar and press <code>Enter</code> to open the <em>Troubleshooting Information</em> page, locate the program folder and the profile folder:</p>
								<ul>
									<li>
										<p>Under <em>Application Binary</em>, find the path of the program folder. For example:</p>
										<ul>
											<li>Windows — <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS — <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux — <code>/opt/firefox</code> or <code>/usr/lib/firefox</code> (use <code>/etc/firefox</code> instead if the path starts with <code>/snap/firefox</code>, and create the folder if it does not exist)</li>
										</ul>
									</li>
									<li><p>Under <em>Profile Folder</em>, click <em>Open Folder</em> to access it.</p></li>
								</ul>
							</li>
							<li>
								<p>Go to the <a href="https://github.com/alice0775/userChrome.js">official page</a>, find the <em>Go to file</em> search box on the left of the green <em>Code</em> button, or simply press the <code>T</code> key to focus it:</p>
								<ul>
									<li>Type <code>userChrome.js</code> and choose the latest version, typically called <code>xxx/userChrome.js</code>. Click the download button to save the file.<br><img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/github-download-file.png"></li>
									<li>Type <code>install_folder</code> and choose the latest version, typically called <code>xxx/install_folder</code>. Download both the <code>config.js</code> and <code>defaults/pref/config-prefs.js</code> files.</li>
								</ul>
								<p>⚠️ Creating the files by copy-paste or other methods may cause incorrect encoding.</p>
							</li>
							<li>
								<p>Place the required files into the program folder:</p>
								<ul>
									<li>Place the <code>config.js</code> file into the program folder (admin rights may be needed).</li>
									<li>Place the <code>config-prefs.js</code> file into the <code>defaults\pref</code> sub-folder under the program folder.</li>
								</ul>
							</li>
							<li>
								<p>Place the required file into the profile folder:</p>
								<ul>
									<li>Create the <code>chrome</code> folder in the profile folder if it does not exist.</li>
									<li>Place the <code>userChrome.js</code> file into the <code>chrome</code> folder.</li>
								</ul>
							</li>
							<li><p>Click the <em>Clear startup cache…</em> button at the top right of <em>about:support</em> to restart Firefox.</p></li>
							<li>
								<p>Verify that the installation works properly:</p>
								<ul>
									<li>
										<p>Press <code>Ctrl</code>+<code>Shift</code>+<code>J</code> to open the <em>Browser Console</em>. Enable the <em>Logs</em> and the <em>Browser</em> filters, enter <code>getScripts</code> in the *Filter Output*, and verify that the related logs appear.</p>
										<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/alice-scriptloader-en.png">
									</li>
								</ul>
							</li>
						</ol>
					</details>
				</li>
				<li>
					<p><a href="https://bitbucket.org/BSTweaker/userchromejs/src/master/loader/"><em>BSTweaker/UserChromeJS</em></a></p>
					<details>
						<summary>Installation Steps</summary>
						<p></p>
						<p>📝 These steps are provided as a simple reference. For complete and accurate instructions, please consult the official page above (Japanese).</p>
						<ol>
							<li>
								<p>Type <code>about:support</code> in the address bar and press <code>Enter</code> to open the <em>Troubleshooting Information</em> page, locate the program folder and the profile folder:</p>
								<ul>
									<li>
										<p>Under <em>Application Binary</em>, find the path of the program folder. For example:</p>
										<ul>
											<li>Windows — <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS — <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux — <code>/opt/firefox</code> or <code>/usr/lib/firefox</code> (use <code>/etc/firefox</code> instead if the path starts with <code>/snap/firefox</code>, and create the folder if it does not exist)</li>
										</ul>
									</li>
									<li><p>Under <em>Profile Folder</em>, click <em>Open Folder</em> to access it.</p></li>
								</ul>
							</li>
							<li>
								<p>Prepare the required files:</p>
								<ul>
									<li>
										<p>Go to the <a href="https://bitbucket.org/BSTweaker/userchromejs/src/master/loader/">official page</a>, copy the source code shown there, and save it as a file named <code>config.js</code> using UTF-8 encoding without BOM.</p>
										<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/BSTweaker-config-js.png">
									</li>
									<li>
										<p>Create a file named <code>config-prefs.js</code> with the following content, also saved in UTF-8 encoding without BOM:</p>
										<pre>pref("general.config.obscure_value", 0);<br>pref("general.config.filename", "config.js");<br>pref("general.config.sandbox_enabled", false);</pre>
									</li>
									<li>
										<p>Download the <a href="https://bitbucket.org/BSTweaker/userchromejs/src/master/loader/UserChromeJSLoader.mjs"><code>UserChromeJSLoader.mjs</code></a> file:</p>
										<img src="https://cdn.jsdelivr.net/gh/Merci-chao/userChrome.js@main/screenshots/BSTweaker-save-file.en.png">
									</li>
								</ul>
							</li>
							<li>
								<p>Place the required files into the program folder:</p>
								<ul>
									<li>Place the <code>config.js</code> file into the program folder (admin rights may be needed).</li>
									<li>Place the <code>config-prefs.js</code> file into the <code>defaults\pref</code> sub-folder under the program folder.</li>
								</ul>
							</li>
							<li>
								<p>Place the required file into the profile folder:</p>
								<ul>
									<li>Create the <code>chrome</code> folder in the profile folder if it does not exist.</li>
									<li>Place the <code>UserChromeJSLoader.mjs</code> file into the <code>chrome</code> folder.</li>
								</ul>
							</li>
							<li><p>Click the <em>Clear startup cache…</em> button at the top right of <em>about:support</em> to restart Firefox.</p></li>
							<li>
								<p>Verify that the installation works properly:</p>
								<ul>
									<li>Check that a new menu item <em>UserChromeJSLoader</em> appears under the <em>Tools</em> menu (<code>Alt</code>+<code>T</code>).</li>
								</ul>
							</li>
						</ol>
					</details>
				</li>
				<li>
					<p><a href="https://github.com/Endor8/userChrome.js"><em>Endor8/userChrome.js</em></a></p>
					<details>
						<summary>Installation Steps</summary>
						<p></p>
						<p>📝 These steps are provided as a simple reference. For complete and accurate instructions, please consult the official page above (German).</p>
						<ol>
							<li><p>Get the <code>Firefox-anpassungen.zip</code> file from the <a href="https://raw.githubusercontent.com/Endor8/userChrome.js/master/userChrome/Dateien/Firefox-anpassungen.zip">direct link</a>, or from the <a href="https://github.com/Endor8/userChrome.js/tree/master/userChrome">official page</a>.</p></li>
							<li>
								<p>Type <code>about:support</code> in the address bar and press <code>Enter</code> to open the <em>Troubleshooting Information</em> page, locate the program folder and the profile folder:</p>
								<ul>
									<li>
										<p>Under <em>Application Binary</em>, find the path of the program folder. For example:</p>
										<ul>
											<li>Windows — <code>C:\Program Files\Mozilla Firefox</code></li>
											<li>macOS — <code>/Applications/Firefox.app/Contents/Resources</code></li>
											<li>Linux — <code>/opt/firefox</code> or <code>/usr/lib/firefox</code> (use <code>/etc/firefox</code> instead if the path starts with <code>/snap/firefox</code>, and create the folder if it does not exist)</li>
										</ul>
									</li>
									<li><p>Under <em>Profile Folder</em>, click <em>Open Folder</em> to access it.</p></li>
								</ul>
							</li>
							<li>
								<p>Extract the <code>Firefox-anpassungen.zip</code> file and place the contents into the correct folders:</p>
								<ul>
									<li>Place the <code>userChromeJS</code> folder and the <code>config.js</code> file into the program folder (admin rights may be needed).</li>
									<li>Place the <code>config-prefs.js</code> file into the <code>defaults\pref</code> sub-folder under the program folder.</li>
									<li>Place the <code>chrome</code> folder into the profile folder.</li>
								</ul>
							</li>
							<li><p>Click the <em>Clear startup cache…</em> button at the top right of <em>about:support</em> to restart Firefox.</p></li>
						</ol>
					</details>
				</li>
			</ul>
			<p>There is no difference among them for applying this script, so simply choose the one you prefer.</p>
			<p>🚨 It is very common for script loaders to stop working after a Firefox update. Please check the pages above for the new version of your script loader if this happens.</p>
		</li>
		<li>
			<p>Make sure that no other tab-related scripts and customized styles are currently in use. Just in case, temporarily move all other <code>*.uc.js</code> and <code>userChrome.css</code> files out of the <code>chrome</code> folder.</p>
			<p>🚨 There are many reports of issues caused by conflicts with customized styles in <code>userChrome.css</code>. It is highly recommended to remove all styles related to tabs or the tab bar first, then rewrite afterward if the settings below do not cover.</p>
			<p>📝 Depends on your OS settings, file extensions may be hidden by default. For example, <code>*.uc.js</code> and <code>userChrome.css</code> will be displayed as <code>*.uc</code> and <code>userChrome</code> only. You can right-click on the file and select <em>Properties</em> to check its file type and extension.</p>
		</li>
		<li>
			<p>Download the 📥 <a href="https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/MultiTabRows@Merci.chao.uc.js">script file</a> (right-click and save as) and place it in the <code>chrome</code> folder (or in the <code>chrome\JS</code> sub-folder if you are using <em>MrOtherGuy/fx-autoconfig</em>).</p>
			<p>⚠️ Creating the file by copy & paste or other methods may cause incorrect encoding.</p>
			<p>⛔ DO NOT modify the file name during or after saving.</p>
		</li>
		<li>
			<p>Restart Firefox to apply.</p>
		</li>
		<li>
			<p>If you moved some files out of the <code>chrome</code> folder in step 3, please confirm that this script works as expected. Once verified, you can move the files back. If any conflicts arise, modify the scripts and the style rules in <code>userChrome.css</code> accordingly. If you need help, please provide the information 🛟 <a href="https://github.com/Merci-chao/userChrome.js/discussions/new?category=q-a">here</a>.</p>
		</li>
	</ol>
</details>

## Settings
Open [*about:config*](https://support.mozilla.org/kb/about-config-editor-firefox) and search for the prefix `userChromeJS.multiTabRows@Merci.chao.`. Settings shown in gray are disabled due to dependency on other preferences.

<details>
	<summary>Using <code>user.js</code> (Not Recommended)</summary>
	<p></p>
	<p>Be sure to include the prefix <code>userChromeJS.multiTabRows@Merci.chao.</code>. Example:</p>
	
```js
user_pref("userChromeJS.multiTabRows@Merci.chao.maxTabRows", 5);
```

<p>⚠️ Many of these settings may not take effect due to dependencies with other preferences. It is strongly recommended to configure them via <em>about:config</em> rather than using <code>user.js</code>.</p>
</details>

### Interactions

| Name (w/ prefix) | Description |
| ------------- | ------------- |
| `animateTabMoveShiftKeyToPause` | <p>🔸 **Pause Drag Animation with Shift Key**</p><p>When pressing `Shift` key, pause the drag & drop animation and show the drop indicator instead. This feature can be helpful in special situations where it is difficult to move items next to a specific one in another row.</p> |
| `animateTabMoveUnderLimit` | <p>🔸 **Drag Animation Limit**</p><p>When the number of visible tabs reaches this amount, disable the drag & drop animation and show the drop indicator instead. If dragging becomes sluggish with many tabs, consider lowering this value. If you prefer to always use the indicator for moving tabs, set the value below `3` to effectively force indicator mode.</p> |
| `animationDuration` | <p>🔸 **Animation Duration**</p><p>Duration of animations in milliseconds, valid range: `0` - `1000`. Setting the value to `0` will disable all tab‑related animations.</p><p>📝 Lengthy animations could strain system performance.</p><p>📝 Animations may be disabled due to Firefox or OS settings, see [`ui.prefersReducedMotion`](#reducedMotion).</p> |
| `dragStackPreceding` | <p>🔸 **Stack Preceding Tabs on Drag**</p><p>Stack the preceding selected tabs of the dragged one (see [`browser.tabs.dragDrop.multiselectStacking`](#multiselectStacking)). When dragging the middle tab among selected ones, the following ones of the selected tabs may move forward undesirably. Disabling this setting can avoid the issue.</p> |
| `dragToGroupHighlight` | <p>🔸 **Drag-to-Group Highlight**</p><p>Highlights the dragged tabs when they are going to be grouped. Not available on Firefox 115 and 153.</p> |
| `dynamicMoveOverThreshold` | <p>🔸 **Smooth Dragging**</p><p>Make tab-dragging movement smoother in certain scenarios, e.g. dragging pinned or grouped tabs. Not available on Firefox 115, or `browser.tabs.dragDrop.createGroup.enabled` is `false`.</p> |
| `hideDragPreview` | <p>🔸 **Hide Drag Preview**</p><p>Hide the drag preview that appears next to the cursor during dragging:</p><ul><li>`0` - never</li><li>`1` - tab groups only</li><li>`2` - tabs only</li><li>`3` - both</li></ul> |
| `hidePinnedDropIndicator` | <p id="hidePinnedDropIndicator">🔸 **Hide Pinned Drop Indicator**</p><p>Hide the indicator that appears when dragging a tab to pin it, if there are no existing pinned tabs. Not available on Firefox 115.</p> |
| `hideScrollButtonsWhenDragging` | <p>🔸 **Hide Scroll Buttons on Drag**</p><p>Visually hide the up/down scroll buttons when dragging.</p> |
| `linesToDragScroll` | <p>🔸 **Drag Scroll Rows**</p><p>How many rows to scroll when dragging tabs to top/bottom edge. Minimum: `1`.</p> |
| `linesToScroll` | <p>🔸 **Wheel Scroll Rows**</p><p>How many rows to scroll when using the mouse wheel. Minimum: `1`.</p> |
| `previewPanelNoteEditable` | <p>🔸 **Editable Notes in Preview Panel**</p><p>Allow the tab preview panel to be hovered and the note inside to be editable when the tab note feature of Firefox is enabled. Not available on Firefox 115 and 160+.</p> |
| `previewPanelShifted` | <p>🔸 **Shift Preview Panel**</p><p>Shift the preview panel when there are multiple rows, reducing the effect of the panel blocking items in the rows underneath. Affects tabs only when `previewPanelNoteEditable` is `true`. Not available on Firefox 115.</p><ul><li>`0` - never</li><li>`1` - for groups</li><li>`2` - for tabs</li><li>`3` - for both</li></ul> |
| `previewPanelShiftedAlways` | <p>🔸 **Always Shift Preview Panel**</p><p>Shift the preview panel even when there is only one row.</p> |
| `scrollButtonsSize` | <p>🔸 **Scroll Button Height**</p><p>The height (in pixels) of the scroll buttons during dragging. Minimum: `0`, but it will be rendered as at least 2 device pixels in height; the maximum is limited to half the tab height.</p> |

### Tab Bar Layout

| Name (w/ prefix) | Description |
| ------------- | ------------- |
| `autoCollapse` | <p>🔸 **Auto Collapse Tabs**</p><p>Tabs will collapse to a single row when the cursor is not hovering. Enabling this feature will forcibly disable `tabsUnderControlButtons` and `positionPinnedTabs`. On Firefox 115, setting `layout.css.has-selector.enabled` as `true` is required.</p><p>🧪 Experimental feature.</p> |
| `autoCollapseDelayCollapsing` | <p>🔸 **Collapse Delay**</p><p>Delay before collapsing the tabs when the cursor moves away (in milliseconds). Minimum: `0`.</p> |
| `autoCollapseDelayExpanding` | <p>🔸 **Expand Delay**</p><p>Delay before expanding the tabs when the cursor hovers over them (in milliseconds). Minimum: `0`.</p> |
| `compactControlButtons` | <p>🔸 **Compact Control Buttons**</p><p>Display the window control buttons to a compact size. Not available on Windows 7 and 8, or when the title bar is showing. Affects only web apps when the menu bar is displayed.</p> |
| `controlButtonsAutoHide` | <p>🔸 **Auto-Hide Control Buttons**</p><p>Hide the window control buttons and show them when the cursor enters the top corner or leaves the window from the top corner:</p><ul><li>`0` - disabled</li><li>`1` - only on maximized windows</li><li>`2` - on all windows</li></ul><p>Not available on Windows 7 and 8, or when the title bar is showing. Affects only web apps when the menu bar is displayed.</p> |
| `controlButtonsAutoHideOnTriggerExit` | <p>🔸 **Hide on Leaving Trigger**</p><p>On maximized windows, control buttons hide when the cursor leaves the trigger area; when set to `false`, they only hide once the cursor fully leaves the buttons. Not available on Firefox 115.</p> |
| `controlButtonsAutoHideTriggerHeight` | <p>🔸 **Trigger Height for Showing Control Buttons**</p><p>The height of the trigger area.</p> |
| `hamburgerMenuOnTabBar` | <p>🔸 **Menu Button on Tab Bar (Smart Windows)**</p><p>Setting it to `false` moves the Firefox menu button (☰) back to the navigation toolbar on smart windows. Forcibly inactivated when `tabsAtBottom` is enabled. Not available on Firefox 115 and 162+.</p> |
| `hideAllTabs` | <p>🔸 **Hide All Tabs Button**</p><p>Hide the *List all tabs* button. Only available on Firefox 115. On newer versions of Firefox, remove it by right-clicking on it and choosing *Remove from Toolbar*.</p> |
| `hideEmptyPlaceholderWhenScrolling` | <p>🔸 **Hide Empty Floating Area when Scrolling**</p><p>If there is no item in the upper corner, hide the empty area in that corner when the tab bar is scrollable, available when `tabsUnderControlButtons` is `2`.</p> |
| `justifyCenter` | <p>🔸 **Center Justify Tabs**</p><p>Justify tabs to the center horizontally:</p><ul><li>`0` - never</li><li>`1` - when there is only one row</li><li>`2` - always (behaviors such as closing tabs and collapsing tab groups may differ slightly)</li></ul> |
| `maxTabRows` | <p>🔸 **Maximum Tab Rows**</p><p>Maximum number of rows to display at once. Minimum: `1`.</p><p>📝 The actual count depends on the window width, refer to `rowIncreaseEvery`.</p> |
| `newTabButtonAfterLastTab` | <p>🔸 **New Tab Button after Last Tab**</p><p>Place the New Tab button after the last tab. When disabled, the button follows the position specified in toolbar customization.</p><p>📝 The New Tab button stays after the last tab only when it is placed directly after the tabs.</p> |
| `positionPinnedTabs` | <p>🔸 **Pinned Tabs Fixed Position**</p><p>Position pinned tabs as a fixed grid before normal tabs when the tab bar is scrollable.</p> |
| `privateBrowsingIconOnNavBar` | <p>🔸 **Private Browsing Icon on Navigation Toolbar**</p><p>Move the private window icon to the navigation toolbar. Not available on Firefox 115. Forcibly activated when `tabsAtBottom` is enabled.</p> |
| `rowIncreaseEvery` | <p>🔸 **Row Increase per Width**</p><p>Each time the window width increases by this amount, one more row is allowed to be displayed. A narrower window will therefore show fewer rows at once. When set to the minimum value `0`, the maximum number of rows is directly allowed to be displayed.</p> |
| `rowStartIncreaseFrom` | <p>🔸 **Row Increase Start Width**</p><p>When the window width is larger than this number plus `rowIncreaseEvery`, multi-row display is allowed.</p> |
| `smartWindowButtonOnNavBar` | <p>🔸 **Smart Window Button on Navigation Toolbar**</p><p>On classic windows, move the Firefox Smart Window switching button to the navigation toolbar. Forcibly activated when `tabsAtBottom` is enabled. Available on Firefox 149 to 153. Directly move the button via *Customize Toolbar* on Firefox 154+.</p> |
| `spaceAfterTabs` | <p>🔸 **Top-Right Space**</p><p>Empty space before the window control buttons. Minimum: `0`. Available when the title bar is hidden. Affects only web apps when the menu bar is displayed.</p><p>📝 Starting with Firefox 155, a blank space called *Flexible Space* is added to the right end of the tab bar by default. If you do not want this space, right-click the toolbar to enter the customization mode then remove it.</p> |
| `spaceAfterTabsOnMaximizedWindow` | <p>🔸 **Top-Right Space (Maximized)**</p><p>Empty space before the window control buttons, when maximized. Minimum: `0`. Available when the title bar is hidden. Affects only web apps when the menu bar is displayed.</p> |
| `spaceBeforeTabs` | <p>🔸 **Top-Left Space**</p><p>Empty space on the top left corner of the window. Minimum: `0`. Available when the title bar is hidden. Affects only web apps when the menu bar is displayed.</p> |
| `spaceBeforeTabsOnMaximizedWindow` | <p>🔸 **Top-Left Space (Maximized)**</p><p>Empty space on the top left corner of the window, when maximized. Minimum: `0`. Available when the title bar is hidden. Affects only web apps when the menu bar is displayed.</p> |
| `tabsAtBottom` | <p>🔸 **Tab Bar Position**</p><p>Position the tab bar beneath:</p><ul><li>`0` - the menu bar</li><li>`1` - the navigation toolbar</li><li>`2` - the bookmarks toolbar</li><li>`-1` - the browser content</li></ul><p>Not available on Firefox 115.</p><p>📝 Starting with Firefox 155, a blank space called *Flexible Space* is added to the right end of the tab bar by default. If you do not want this space, right-click the toolbar to enter the customization mode then remove it.</p> |
| `tabsbarItemsAlign` | <p>🔸 **Tab Bar Items Alignment**</p><p>Alignment of the items (mainly buttons) in the tab bar when there are multiple rows:</p><ul><li>`start` - top</li><li>`center` - middle</li><li>`end` - bottom</li></ul>This setting is only valid when `tabsUnderControlButtons` is `0`, or `1` with the tab bar is scrollable. |
| `tabsUnderControlButtons` | <p>🔸 **Full-Width Tab Bar Usage**</p><p>Tabs starting from the second row use the full width of the tab bar:</p><ul><li>`0` - never</li><li>`1` - when the tab bar is not scrollable (legacy option, not recommended)</li><li>`2` - always</li></ul> |
| `thinScrollbar` | <p>🔸 **Thin Scrollbar**</p><p>Use a thin scrollbar without up and down buttons when the tab bar is scrollable.</p> |

### Tab Sizing

📝 Not recommended to set narrower than the default value, as Firefox is not designed to be more compact than the default options and unexpected glitches may occur. These settings may be overridden by rules in `userChrome.css` and have no effect.

| Name (w/ prefix) | Description |
| ------------- | ------------- |
| `gapAfterPinned` | <p>🔸 **Gap After Pinned Tabs**</p><p>Empty space between the pinned tabs and normal tabs. Minimum: `0`.</p> |
| `lastRowTabsFlexible` | <p>🔸 **Flexible Width for Last Row Tabs**</p><p>Tabs in the last row have flexible width when multiple rows are present. Forcibly activated when `justifyCenter` is `2`.</p> |
| `pinnedTabsFlexWidth` | <p>🔸 **Pinned Tabs Flexible Width**</p><p>Make pinned tab sizing behave like normal tabs. Enabling this feature will forcibly disable `positionPinnedTabs`.</p> |
| `pinnedTabsFlexWidthIndicator` | <p>🔸 **Pinned Tabs Background**</p><p>Show a light background on pinned tabs when `pinnedTabsFlexWidth` is enabled.</p> |
| `tabContentHeight` | <p>🔸 **Tab Content Height**</p><p>Height of tab content. Minimum: `16`.</p> |
| `tabContentHeightCompact` | <p>🔸 **Tab Content Height in Auto-Compact**</p><p>Compact mode size when automatic window density is selected in Firefox 154+. The value is capped to the standard mode value.</p> |
| `tabCornerRadius` | <p>🔸 **Tab Corner Radius**</p><p>The radius of the rounded corners of tabs. Set to `-1` to apply the default value.</p> |
| `tabHorizontalMargin` | <p>🔸 **Tab Horizontal Margin**</p><p>Horizontal space around tab. Minimum: `0`.</p> |
| `tabHorizontalPadding` | <p>🔸 **Tab Horizontal Padding**</p><p>Horizontal padding of tab. Minimum: `0`.</p> |
| `tabHorizontalPaddingCompact` | <p>🔸 **Tab Horizontal Padding in Auto-Compact**</p><p>Compact mode size when automatic window density is selected in Firefox 154+. The value is capped to the standard mode value.</p> |
| `tabMaxWidth` | <p>🔸 **Tab Maximum Width**</p><p>Maximum width of tabs, including the surrounding white space. Use `browser.tabs.tabMinWidth` for the minimum width, and the actual maximum width will never be lower than that.</p> |
| `tabVerticalMargin` | <p>🔸 **Tab Vertical Margin**</p><p>Vertical space around tab. Minimum: `0`.</p> |
| `tabVerticalMarginCompact` | <p>🔸 **Tab Vertical Margin in Auto-Compact**</p><p>Compact mode size when automatic window density is selected in Firefox 154+. The value is capped to the standard mode value.</p> |

### Appearance

| Name (w/ prefix) | Description |
| ------------- | ------------- |
| `floatingBackdropBlurriness` | <p>🔸 **Floating Area Background Blurriness**</p><p>How blurry the background of the floating blocks is when the tab bar is scrollable, available when `tabsUnderControlButtons` is `2`. Minimum: `0`. Not available on Firefox 115 and in some cases where the blur effect cannot be applied.</p> |
| `floatingBackdropClip` | <p>🔸 **Floating Area Clip Behind**</p><p>Clip the area covered by the floating blocks when the tab bar is scrollable, available when `tabsUnderControlButtons` is `2`.</p> |
| `floatingBackdropOpacity` | <p>🔸 **Floating Area Background Opacity**</p><p>How opaque the background of the floating blocks is when the tab bar is scrollable, available when `tabsUnderControlButtons` is `2` and `floatingBackdropClip` is `false`. Valid range: `0` - `100`.</p> |
| `nativeWindowStyle` | <p>🔸 **Native Window Style**</p> <p>Remove the background and display the native system style of windows, e.g. transparency effects of Windows 11 and effects from tools like [*DWMBlurGlass*](https://github.com/Maplespe/DWMBlurGlass). To achieve the full visual effect on Windows 11, you may also need to enable `widget.windows.mica`. This behaves similarly to `browser.theme.windows.accent-color-in-tabs.enabled` when DWM tools are not used on Windows 10. It also allows you to remove the background color on themes designed with patterns with transparency.</p><p>📝 Enabling this setting on Windows 7 and 8 when using themes may cause the window control buttons to be covered by the theme background image.</p> |
| `scrollbarThumbColor` | <p>🔸 **Scrollbar Thumb Color**</p><p>Color of the scrollbar thumb, must be a valid CSS color, variable, or the keyword `auto`.</p> |
| `scrollbarTrackColor` | <p>🔸 **Scrollbar Track Color**</p><p>Color of the scrollbar track, must be a valid CSS color, variable, or the keyword `auto`.</p> |
| `showScrollShadow` | <p>🔸 **Show Scroll Shadow**</p><p>Show shadow on the top and bottom edges when the tab bar is scrollable.</p> |
| `themeGradientOpacity` | <p>🔸 **Theme Gradient Opacity**</p><p>Opacity of the theme's gradient image, valid range: `0` - `100`. Changing this setting cannot increase the opacity if the original image contains transparency. Available when using themes that apply a gradient image in the toolbar area (e.g. Firefox themes for Firefox 155+).</p> |
| `themeImageSize` | <p>🔸 **Theme Image Size**</p><p>When using themes with background images, size the image according to:</p><ul><li>`-1` - the original size of the image</li><li>`0` - the maximum number of rows allowed</li><li>`1` - the maximum number of rows allowed within the current window width</li><li>`2` - the current number of rows</li></ul><p>The best choice depends on your preference and the design of the theme. No difference when the image height is large enough to support the number of rows.</p> |
| `toolbarColorOpacity` | <p>🔸 **Toolbar Color Opacity**</p><p>Opacity of the background color of toolbars, and the dividing line between the navigation toolbar and the tab bar, valid range: `0` - `100`. Changing this setting cannot increase opacity if the original color contains transparency.</p> |
| `urlBarColorOpacity` | <p>🔸 **Address Bar Color Opacity**</p><p>Opacity of the background color of the address bar and the search bar, valid range: `0` - `100`. Changing this setting cannot increase opacity if the original color includes transparency.</p> |

### Miscellaneous

| Name (w/ prefix) | Description |
| ------------- | ------------- |
| `checkUpdate` | <p>🔸 **Check for Updates**</p><p>Check for a new version of this script when Firefox starts up or opens new windows. Set to `1` to enable or `0` to disable. The value will be updated with the last checking time (e.g. `1793203200`). Execute the check immediately in a new window by resetting it to `1`.</p><p>💡 Enabling it is strongly recommended, as outdated scripts are unlikely to function properly on newer versions of Firefox.</p><p>📝 Updates for this script will not be notified when using older versions of Firefox (except ESR versions).</p> |
| `checkUpdateAutoApply` | <p>🔸 **Auto Apply Updates**</p><p>Update the script file automatically when there is a new version:</p><ul><li>`1` - never</li><li>`2` - always</li><li>`3` - always and silently, also receive updates for minor changes and fixes that do not trigger notifications</li></ul> |
| `checkUpdateFrequency` | <p>🔸 **Update Check Frequency**</p><p>How often to check for new versions (days). Minimum: `1`.</p> |
| `currentVersion` | <p>🔸 **Current Version**</p><p>The version number you are currently using.</p> |
| `debugMode` | <p>🔸 **Debug Mode**</p><p>⛔ Not for general use.</p> |
| `incompatible` | <p>🔸 **Incompatible Info**</p><p>This item only appears when you are running an incompatible version of Firefox. Modifying it will cause the compatibility alert to show up again when Firefox starts up.</p> |

### Firefox Built-in Settings

| Name (w/o prefix) | Description |
| ------------- | ------------- |
| `browser.compactmode.auto.threshold` | <p>🔸 **Auto Compact Threshold**</p><p>Switch to compact mode if the ratio of the tab height in compact mode to the window content height exceeds this value. Effective only when automatic window density is selected in Firefox 154+.</p><p>📝 Other factors besides height can also trigger the switch.</p> |
| `browser.tabs.dragDrop.createGroup.delayMS` | <p>🔸 **Drag to Create Tab Group Delay**</p><p>Time to wait (in milliseconds) before starting to group tabs during dragging. Not available on Firefox 115.</p> |
| `browser.tabs.dragDrop.createGroup.enabled` | <p>🔸 **Drag to Create Tab Group**</p><p>Drag tabs together to create tab groups. Not available on Firefox 115.</p> |
| `browser.tabs.dragDrop.dragToPin.enabled` | <p>🔸 **Drag to Pin Tabs**</p><p>Enable tab pinning/unpinning via drag & drop in the same window, e.g. whether dropping tabs onto the pinned tabs will pin them. Create a new boolean preference with this name to toggle.</p> |
| `browser.tabs.dragDrop.moveOverThresholdPercent` | <p>🔸 **Drag Overlap Threshold**</p><p>Percentage of overlap required when dragging to move. `100 - n` defines the grouping threshold. For example, if the value is `80`, then overlapping 20%+ will group tabs, while overlapping 80%+ will move them over. Valid range: `0` - `100`. The value is locked at `50` in the following cases: </p><ul><li>when moving to another row</li><li>when using Firefox 115</li><li>when dragging to group tabs is disabled</li><li>in certain scenarios when `dynamicMoveOverThreshold` is enabled</li></ul> |
| `browser.tabs.dragDrop.multiselectStacking` | <p id="multiselectStacking">🔸 **Tab Stacking**</p><p>Enable tab stacking when dragging tabs. Create a new boolean preference with this name to toggle.</p> |
| `browser.tabs.dragDrop.pinInteractionCue.delayMS` | <p>🔸 **Pinned Drop Indicator Delay**</p><p>Time to wait (in milliseconds) before showing the <a href="#hidePinnedDropIndicator">pinned drop indicator</a>. Not available on Firefox 115.</p> |
| `browser.tabs.tabClipWidth` | <p>🔸 **Close Button Display Width**</p><p>Close buttons will show on the tabs that are wider than this size. Takes effect in new windows after changing. When the value is:</p><ul><li>equal to or larger than `tabMaxWidth` - never show close buttons on non-selected tabs</li><li>smaller than `browser.tabs.tabMinWidth` - always show close buttons on non-selected tabs</li></ul> |
| `browser.tabs.tabMinWidth` | <p>🔸 **Tab Minimum Width**</p><p>Minimum width of normal tabs, including the white space around. Minimum: `50`.</p> |
| `browser.theme.windows.accent-color-in-tabs.enabled` | <p>🔸 **Accent Color in Toolbars**</p><p>Apply the system accent color to toolbars when using the default theme (Windows 10 and 11 only, when enabling apply accent color to title bars).</p> |
| `ui.prefersReducedMotion` | <p id="reducedMotion">🔸 **Reduce Motion**</p><p>Disable most animations:</p><ul><li>`0` - never</li><li>`1` - always</li><li>Not configured - system default</li></ul> |
| `widget.windows.mica` | <p>🔸 **Mica Style**</p><p>Apply the window transparency effect on Windows 11.</p> |
| `widget.windows.mica.toplevel-backdrop` | <p>🔸 **Mica Backdrop Effect**</p><p>Choose the effect of the window backdrop (Windows 11):</p><ul><li>`0` - auto</li><li>`1` - Mica</li><li>`2` - Acrylic</li><li>`3` - Mica Alt</li></ul> |

## Changelog
📥 [Download the Latest Version](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/MultiTabRows@Merci.chao.uc.js) (right-click and save as)

[**Version 4.15.5**](https://github.com/Merci-chao/userChrome.js/raw/36a9e73ec33e41bf1577cd1b1acb43f3fc8bfd91/MultiTabRows@Merci.chao.uc.js)
- Updated for Firefox 164.
- Added animation when restoring tab groups from the Tab Groups button.

[**Version 4.15.4**](https://github.com/Merci-chao/userChrome.js/raw/0f082d41b3d51a0f4d46f2110a7e7a95367e1173/MultiTabRows@Merci.chao.uc.js)
- Fixed an issue where dragging split views on the first or last visible row might cause an incorrect scroll position.
- Updated for Firefox 163.

[**Version 4.15.3**](https://github.com/Merci-chao/userChrome.js/raw/bb1605bb0e1efe91981a193123148e8fbcf047ff/MultiTabRows@Merci.chao.uc.js)
- Added `dragToGroupHighlight`: Highlights the dragged tabs when they are going to be grouped. Available when Nova is applied.
- Updated for Firefox 162.

[**Version 4.15.2**](https://github.com/Merci-chao/userChrome.js/raw/c444f36d73cbd9a0fec2cb6505068db78bbd4577/MultiTabRows@Merci.chao.uc.js)
- Improvement
  - Updated for Firefox 161.
- Fixes
  - Error and animation glitches that occurred when dragging multiple tabs in specific situations.
  - After collapsing a tab group, tab sizes might not be released immediately once the cursor leaves the tab bar.

[**Version 4.15.1**](https://github.com/Merci-chao/userChrome.js/raw/e83c452d1dd3c44a26d19736a94ffd8d7f3938d2/MultiTabRows@Merci.chao.uc.js)
- Fixed the following issues when showing the title bar in certain situations:
	- `themeGradientOpacity` was not available.
	- Missing background of the floating areas.

<details>
<summary>Old Versions</summary><p></p>

[**Version 4.15**](https://github.com/Merci-chao/userChrome.js/raw/fc56af7ed06d1fcf65e3d674a99028f23bc64d1f/MultiTabRows@Merci.chao.uc.js)
- Improvements
	- Added support for macOS.
	- Added support for showing window control buttons on the left on Linux.
- Changes
	- Dropped support for Firefox 140.
	- `previewPanelNoteEditable` will no longer work and be removed on Firefox 160 and beyond.
- Fixes
	- Auto-hiding window control buttons did not work as expected when the tab bar was not at the top.
	- `themeGradientOpacity` was not available for custom themes.
	- Background color of the navigation toolbar was incorrect on web apps when the tab bar was at the top.
	- Dragging unsupported items onto the top or bottom edge of the tab bar caused the tabs to scroll.

[**Version 4.14**](https://github.com/Merci-chao/userChrome.js/raw/6ef3e1fc3e0eb55bdbd51c00336c054ce00820e9/MultiTabRows@Merci.chao.uc.js)
- Improvements
	- Auto-Hide Control Buttons related:
		- Window control buttons will temporarily appear when the cursor leaves the window from the top corner.
		- `controlButtonsAutoHideOnTriggerExit` now only applies to maximized windows and is enabled by default on Windows.
	- Updated for Firefox 159.
- Fixes
	- `hideDragPreview` did not work as expected on Linux.
	- Minor layout issues.

[**Version 4.13**](https://github.com/Merci-chao/userChrome.js/raw/cd493f61adfceab7f1e89da94aba821f34c8767f/MultiTabRows@Merci.chao.uc.js)
- Change
	- Dropped support for Nova on Firefox versions below 156.
- Improvements
	- Updates for Firefox 158.
	- Minor code refactoring.
- Fixes
	- Visual glitch that occurred when moving multiple tabs near the edges to scroll up or down.
	- Tabs scrolled unexpectedly after expansion with `autoCollapse` enabled.

[**Version 4.12.2**](https://github.com/Merci-chao/userChrome.js/raw/8f2950b0c9a3011eeeea2745a8ba63c1b5af44a6/MultiTabRows@Merci.chao.uc.js)
- Fixed a regression that caused drag‑to‑scroll to not function properly.

[**Version 4.12.1**](https://github.com/Merci-chao/userChrome.js/raw/bf33586088722b10a92eb75503823ecfcb67ea0c/MultiTabRows@Merci.chao.uc.js)
- Fixes
	- Temporary layout misalignment when closing a tab in a split view on the first row.
	- The gradient opacity not applying properly when switching between default themes and installed Nova themes.

[**Version 4.12**](https://github.com/Merci-chao/userChrome.js/raw/10f6007f21f1c914096be5bcc8c7fc5e83aeb77f/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds `controlButtonsAutoHideOnTriggerExit` for the auto-hide control buttons feature: Control buttons hide when the cursor leaves the trigger area.
- Changes
	- Renamed `nativeWindowStyleToolbarColorOpacity`, `nativeWindowStyleURLBarColorOpacity`, and `nativeWindowStyleToolboxGradientOpacity` to `toolbarColorOpacity`, `urlBarColorOpacity`, and `themeGradientOpacity`, removing the dependency on `nativeWindowStyle`.
	- The background color of toolbars can now be recovered by setting `toolbarColorOpacity` to `100` when using `tabsAtBottom` with Nova disabled.
	- `tabHorizontalMargin` now no longer affects the vertical margin of tabs in split views.
	- Adjusted update checking mechanism to be based on calendar date instead of a 24-hour interval.
- Improvements
	- Updates for Firefox 156 and 157.
	- Using an old version of this script with update checking disabled on a new version of Firefox now shows a compatibility alert.
- Fixes
	- Issues when scrolling and using drag & drop on touch devices.

<details>
<summary>Minor Update</summary><p></p>

[**Version 4.11.2.1**](https://github.com/Merci-chao/userChrome.js/raw/b8846ab17bd779b41c1b1cf1f20a8dad463b22c5/MultiTabRows@Merci.chao.uc.js)
- Fixed minor visual defects of Nova in Firefox 155.
</details>

[**Version 4.11.2**](https://github.com/Merci-chao/userChrome.js/raw/87bb5aed31a006dfe1cfc007db0a532e02b130a3/MultiTabRows@Merci.chao.uc.js)
- Updates for Firefox 156.
- Fixed a minor visual defect when using the indicator to move tabs.

[**Version 4.11.1**](https://github.com/Merci-chao/userChrome.js/raw/45dca2a1c86c8afd1bd857b8bb44ad2054284e1f/MultiTabRows@Merci.chao.uc.js)
- Fixed a regression where incorrect behavior occurred when `rowIncreaseEvery` was set to `0` and the window was narrower than `rowStartIncreaseFrom`.
- Updates for Firefox 156.

[**Version 4.11**](https://github.com/Merci-chao/userChrome.js/raw/d3da1d1faa0891d107bad3b9708c342044b5d152/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds `nativeWindowStyleToolboxGradientOpacity`: Opacity of the theme's gradient image. Available when using themes that apply a gradient image in the toolbar area (e.g. Nova themes for Firefox 155+).
	- Allows using `nativeWindowStyle` on Windows 7 and 8.
- Improvements
	- Updates for Firefox 155.
	- Better behavior when dragging tabs up to the first of the previous row in special case.
	- Refactored code of animation.
- Fixes
	- The size of pinned tabs differed from the official design in some cases.
	- The tab bar might remain scrollable unintentionally even after closing the only overflowed tab.
	- When closing the last tab, the preceding tabs might not resize correctly to keep the close button under the cursor if `prefs.tabsUnderControlButtons` was not set to `2`.
	- The corner radius of the new tab button was restricted and stopped matching the tabs beyond a certain point.
	- The Add Note button in the preview panel was difficult to interact with when placing the tab bar below the browser content.
	- Minor animation glitches.
- Regression Fix
	- Tabs might not release their locked size after closing tabs when the cursor moved out of the tab bar.

[**Version 4.10.1**](https://github.com/Merci-chao/userChrome.js/raw/636cb568f5219aa8339a0b0c2a316e6da1c5e551/MultiTabRows@Merci.chao.uc.js)
- Handle the case where Error.stackTraceLimit is read-only.

[**Version 4.10**](https://github.com/Merci-chao/userChrome.js/raw/00f690f1d47437e3c31acdc25a18488ad6829931/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds `tabCornerRadius`: adjust the radius of the rounded corners of tabs. Set to `-1` to apply the default value.
	- Adds `tabContentHeightCompact`, `tabHorizontalPaddingCompact` and `tabVerticalMarginCompact` for Firefox 154+ Nova automatic window density feature support.
- Changes
	- `pinnedTabsFlexWidthIndicator` now is default as `true`, and matches the style of vertical-tabs mode to show light background on tabs instead of pin icon.
	- Setting `hamburgerMenuOnTabBar` to `false` now forces the Firefox menu button to stay in the navigation toolbar on smart windows.
	- Default values of `autoCollapseDelayCollapsing`, `floatingBackdropOpacity` and `scrollButtonsSize` have been tuned.
	- Allows disabling `hideEmptyPlaceholderWhenScrolling` when `tabsAtBottom` is enabled.
- Improvements
	- The floating blocks now have rounded corner when `floatingBackdropClip` is enabled (Firefox 148+).
	- Updates for Nova.
	- Updates for Firefox 153 and 154.
	- Improves the interaction when closing tab or collapsing group in certain situations.
	- Tabs now collapse into a single row during toolbar customization for better operation.
	- Adds animation for the "move tab to start/end" shortcuts.
	- Pinned tabs can now be unpinned by dragging them to the right space.
- Fixes
	- Dragging multiple tabs out of the window but not dropping them to another window caused the tabs to disappear.
	- The distance required for dragging tabs vertically out of the tab bar to detach did not behave as official designed.
	- White space appeared below a full-screen video when placing the tab bar under the browser content.
	- Position of container lines was incorrect on old versions of Firefox.
	- `autoCollapse` related:
		- The address bar covered the expanded tab bar on Firefox 140.
		- Tabs could not be fully displayed when placed under browser content in full screen.
	- Minor layout, animation and drag-and-drop issues.
- Regression Fixes
	- Theme background image displayed incorrectly in full screen.
	- Some themes displayed incorrectly when the tab bar showed beneath the browser content.
	- Audio buttons related:
		- Incorrect position on pinned tabs when enabling `pinnedTabsFlexWidth`.
		- Missing background color when enabling `nativeWindowStyle` with themes.

[**Version 4.9.2**](https://github.com/Merci-chao/userChrome.js/raw/e98e4168878018501e916ee53e8a57475fde5d62/MultiTabRows@Merci.chao.uc.js)
- Improvements
	- Improved compatibility with theme customizing extensions.
	- Updates for Nova.

[**Version 4.9.1**](https://github.com/Merci-chao/userChrome.js/raw/de38d8381282d4097ac7a0c83dbaf9bb169246a0/MultiTabRows@Merci.chao.uc.js)
- Regression Fixes:
	- Could not drop links or bookmarks onto the tab bar to open tabs.
	- The tab bar had an opaque background on Windows 7 and 8.

[**Version 4.9**](https://github.com/Merci-chao/userChrome.js/raw/dcd1edf80d34213cc10beb57c702a38fa3818197/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds new sub-settings for `nativeWindowStyle`:
		- `nativeWindowStyleToolbarColorOpacity`: The opacity of the background color of toolbars, and the dividing line between the navigation toolbar and the tab bar. Available when the tab bar is at the top or Firefox Nova is enabled.
		- `nativeWindowStyleURLBarColorOpacity`: The opacity of the background color of the address bar and the search bar.
	- Adds `hamburgerMenuOnTabBar` (Firefox 153+): Setting it to `false` moves the Firefox menu button (☰) back to the navigation toolbar when Firefox Smart Window is available.
- Improvements
	- Improved theme support and compatibility:
		- `themeImageSize` is now available for themes that have repeated background images, and no more reserving size for the hidden menu bar.
		- `nativeWindowStyle` is now available for themes that have background images, which allows you to remove the background color on themes designed with patterns with transparency.
		- Supports themes that have multiple layers of images.
		- Some themes now have a better presentation when the tab bar is showing beneath the browser content.
		- Updates for Nova UI design of Firefox 152+.
	- Shows alert when running on an incompatible version of Firefox.
- Fixes
	- Animation glitches in special cases and when dragging multiple tabs.
	- Minor visual issues.

[**Version 4.8.1**](https://github.com/Merci-chao/userChrome.js/raw/7b465c52edf88e2175afe29c35996cd4f71aa1b9/MultiTabRows@Merci.chao.uc.js)
- Supports Firefox ESR version (140).

[**Version 4.8.0.1**](https://github.com/Merci-chao/userChrome.js/raw/802f2c376de9b24ff6708a4607c3545f850714bb/MultiTabRows@Merci.chao.uc.js)
- Adds `currentVersion` to display the current version number.

[**Version 4.8**](https://github.com/Merci-chao/userChrome.js/raw/9a9c6cd694b60b8f4ae6069e468450cc4d2f26e4/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds `controlButtonsAutoHide` and related setting: hide the window control buttons and show them when the cursor enters the top right corner.
- Change
	- No longer relies on `security.allow_unsafe_dangerous_privileged_evil_eval` being enabled. Please reset it to `false` if it is not needed for other scripts.
- Improvements
	- Supports Nova UI design of Firefox 152.
	- For `tabsAtBottom` set to `-1`:
		- Supports hiding the tab bar in full screen mode.
		- Menus of the items in tab bar open upward by default.
	- Updates for Firefox 152.
	- Minor layout refinements for media buttons.
- Fixes
	- A potential memory leak issue.
	- Incorrect background and icon color in the sidebar when `tabsAtBottom` was enabled.
	- Animation issues in special cases.
	- Visual issue where stacking tabs looked messy during dragging on some themes.
	- Minor visual and layout issues.

[**Version 4.7.2**](https://github.com/Merci-chao/userChrome.js/raw/e907a3752a237595c93c9c6b69f228b612af1569/MultiTabRows@Merci.chao.uc.js)
- Fixed an issue that could cause the "Reopen Closed Tab" to stop functioning.

[**Version 4.7.1**](https://github.com/Merci-chao/userChrome.js/raw/d684754c50e71e0c0d4159948837e099a02f323a/MultiTabRows@Merci.chao.uc.js)
- Fixed an issue when switching between a tab and a tab inside a collapsed tab group, where one of them belonged to a split view.
- The New Tab button now has an animation when the tab bar switches between scrollable and non-scrollable.

[**Version 4.7**](https://github.com/Merci-chao/userChrome.js/raw/798b230f25123a0556f0fc0c80ed156fd497f600/MultiTabRows@Merci.chao.uc.js)
- Improvement
	- Dragging to group tabs is now supported when using the indicator to move. Modify `browser.tabs.dragDrop.createGroup.enabled` or `browser.tabs.dragDrop.createGroup.delayMS` to adjust the behavior.
- Change
	- Replaced `animateTabMoveMaxCount` with `animateTabMoveUnderLimit`: use the indicator to move when the number of visible tabs reaches the specified amount.
- Fixes
	- Could not apply updates directly when using some script loaders.
	- Issues related to web apps when `tabsAtBottom` was enabled.
	- When using the indicator to move:
		- Tabs might jitter in special cases.
		- The New Tab button was not hidden when the tab bar was scrollable.
	- Minor visual issues in special cases.

<details>
<summary>Minor Update</summary><p></p>

[**Version 4.6.1.1**](https://github.com/Merci-chao/userChrome.js/raw/4e12d4cda2b3d4239901a72fe0786aa12f20883f/MultiTabRows@Merci.chao.uc.js)
- Updates for Firefox 151.
- Fixed the issue where the "Add Note" item did not display when tab notes had just been enabled.
</details>

[**Version 4.6.1**](https://github.com/Merci-chao/userChrome.js/raw/05a819fa133b8814693f2cbe2300770657311fc6/MultiTabRows@Merci.chao.uc.js)
- Adds new option for `themeImageSize`: `-1` - the original size of the image.

[**Version 4.6**](https://github.com/Merci-chao/userChrome.js/raw/10479eb67e6851bb17cbade0aa3861e353bcc942/MultiTabRows@Merci.chao.uc.js)
- New
	- Supports placing the tab bar at the bottom of browser (by setting `tabsAtBottom` to `-1`).
	- Replaces `dynamicThemeImageSize` with `themeImageSize`, which provides a new option.
- Improvements
	- Using the indicator to move tabs no longer relies on Firefox native functions and now produces correct results (related to `animateTabMoveMaxCount` and `animateTabMoveShiftKeyToPause`).
	- Reduces some unnecessary animation to improve performance.
	- Refines the behavior when closing the only tab in the last row.
	- Updates for Firefox 150 and 151.
	- Update-checking will retry tomorrow if a network error occurs.
- Fixes
	- Issues when only one row was allowed.
	- Issues when using the indicator to move tabs.
	- Themes with repeated background image did not behave correctly.
	- Potential freeze when the tab bar was extremely narrow.
	- `gapAfterPinned` did not work in some cases.
	- Minor layout and visual issues in special cases.

[**Version 4.5.1**](https://github.com/Merci-chao/userChrome.js/raw/e109f1131ea71e4d94e5c99f8f8d977af9ceba8a/MultiTabRows@Merci.chao.uc.js)
- Improvements
	- The roundness of the corners of buttons and tabs in the tab bar begins to decrease once the tab content height and horizontal padding are reduced beyond a certain point.
	- Updates for Firefox 150.
	- Fine-tunes the divider in split views.
- Fixes
	- Tab preview panel was wrongly shifted when the tab note feature was disabled.
	- Audio icons and close buttons did not update after dragging tabs.
	- Minor layout issue occurred when start up in special case.

<details>
<summary>Minor Update</summary><p></p>

[**Version 4.5.0.1**](https://github.com/Merci-chao/userChrome.js/raw/1f0f7f439884512fc882c308452b3a504f9489c9/MultiTabRows@Merci.chao.uc.js)
- Fixed minor layout issue in special case.

</details>

[**Version 4.5**](https://github.com/Merci-chao/userChrome.js/raw/4aaf427455b1873ac386f7c2074c7c0474564a30/MultiTabRows@Merci.chao.uc.js)
- Changes
	- Removes `disableDragToPinOrUnpin` and use the built-in preference `browser.tabs.dragDrop.dragToPin.enabled` as a replacement.
	- Removes `dragToGroupTabs` and use the built-in preference `browser.tabs.dragDrop.createGroup.enabled` as a replacement.
- Improvements
	- Improved performance while dragging.
	- Updates for Firefox 149 and 150.
	- Minor adjustments to drag & drop behavior of tab groups.
	- Adjusts the width of scroll buttons and shadow.
- Fixes
	- Dragging to move multiple tabs together might result in incorrect order.
	- Did not scroll to the selected tab when resizing window.
	- Minor bugs in the auto-collapse feature.
	- Minor issue that occurred when scrolling during dragging.
	- `showScrollShadow` did not work on Firefox 115.
	- Minor visual bugs in special cases.

[**Version 4.4**](https://github.com/Merci-chao/userChrome.js/raw/1cd561a9b926abe7d6ee00f39c8347efed860133/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds `showScrollShadow`: Show shadow on the top and bottom edges when the tab bar is scrollable, to align with the interface design of Firefox.
	- Adds `animateTabMoveShiftKeyToPause`: When pressing `Shift` key, pause the drag & drop animation and show the drop indicator instead. Note: Drop position may not behave as expected in certain scenarios due to Firefox bugs.
	- Adds `smartWindowButtonOnNavBar` (Firefox 149+): Move the Firefox Smart Window switching button to the navigation toolbar. Forcibly activated when `tabsAtBottom` is enabled.
- Improvements
	- Adds extra dragging space above the tab bar for easier scrolling and dragging (only when the tab bar is not the topmost).
	- Updates compatibility with:
		- Firefox Smart Window feature;
		- Firefox 149.
	- When `tabsAtBottom` is enabled:
		- The extra dragging space below the tab bar is ensured;
		- Moves the DLP button to the navigation toolbar.
- Fix
	- Drag & drop problems in special cases.

[**Version 4.3.1**](https://github.com/Merci-chao/userChrome.js/raw/4393a0f31b062811872d658884fe1f4803a5eb03/MultiTabRows@Merci.chao.uc.js)
- Improvements
	- Displays a pin/unpin icon next to the drop indicator to identify dragging to pin/unpin.
	- Updates for Firefox 149.
- Fixes
	- Firefox might freeze after drag-and-drop in special case of having many pinned tabs and the window was narrow.
	- Could not rearrange pinned tabs in some cases when the tab bar was scrollable.
	- Some layout update was performed unnecessarily.
	- Minor visual issues when drag-and-drop in special cases.
	- Minor appearance issues in special cases.

[**Version 4.3**](https://github.com/Merci-chao/userChrome.js/raw/8e58bd0162eefb9f258257249dcd10172943826a/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds `lastRowTabsFlexible`: Tabs in the last row have flexible width when multiple rows are present. Forcibly activated when `justifyCenter` is `2`.
	- Adds `positionPinnedTabs`: Position pinned tabs as a fixed grid before normal tabs when the tab bar is scrollable.
	- Adds `newTabButtonAfterLastTab`: Place the New Tab button after the last tab. When disabled, the button follows the position specified in toolbar customization. Note: The New Tab button stays after the last tab only when it is placed directly after the tabs.
	- Adds `previewPanelShiftedAlways`: Shift the preview panel even when there is only one row.
- Improvements
	- Supports locking tab size when closing tabs or collapsing a group when `justifyCenter` is `1`.
	- Refines animations for tab group.
	- Fine-tuning of some minor operational details.
	- Updates for Firefox 149.
	- Updates features related to tab notes.
- Fixes
	- Temporary layout issues occurring when:
		- Dragging a group that was not fully collapsed out of the window;
		- Closing the first tab in a row or the last tab;
		- Grouping tabs by dragging.
	- Minor issues in special-case dragging and animation.

[**Version 4.2**](https://github.com/Merci-chao/userChrome.js/raw/00c0f19da45e1a391a96c5d7203c4a2413cd9360/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds `previewPanelShifted`: Shifts the preview panel when there are multiple rows, reducing the effect of the panel blocking items in the rows underneath. Affects tabs only when `previewPanelNoteEditable` is `true`. Not available on Firefox 115.
		- `0` - never
		- `1` - for groups
		- `2` - for tabs
		- `3` - for both
	- Adds `previewPanelNoteEditable` (for Firefox 148+): Allows the tab preview panel to be hovered, and the note inside to be editable.
- Fixes
	- Continuously and rapidly closing tabs could result in the window being maximized/restored.
	- Issue that occurred when dragging the audio button of a non-selected tab.
	- Tab size locking issue when closing the last tab in certain cases.
	- Adjust the appearance of split view to match the original design.
	- Incorrect tab moved when dragging a non-selected tab from the tab list and drop it onto the tab strip.
	- Issue that occurred when pressing Ctrl to start dragging a split view.
	- Layout issue of tab group labels on older versions of Firefox.
	- Minor layout and visual issues.

[**Version 4.1.3**](https://github.com/Merci-chao/userChrome.js/raw/6c0a12ca3fb872c3f5b4c644454b6b7b69b38eef/MultiTabRows@Merci.chao.uc.js)
- Fixes
	- Firefox could freeze in certain cases when pinned tabs were present and the tab bar became scrollable.
	- `tabHorizontalMargin` did not apply correctly to pinned tabs in Firefox 115.
	- Layout issue occurred in specific cases when modifying `tabContentHeight`.
	- `tabVerticalMargin` might be missing in *about:config* in certain cases.

<details>
<summary>Minor Updates</summary><p></p>

[**Version 4.1.2.5**](https://github.com/Merci-chao/userChrome.js/raw/c6e59860ed977aec878ce0550c5a7f0b8327d0b9/MultiTabRows@Merci.chao.uc.js)
- Adjusts margin of mini-audio button to prevent overlap with tab label.

[**Version 4.1.2.4**](https://github.com/Merci-chao/userChrome.js/raw/d6f43131d380eb5159fdd6a845ed184d20618ccb/MultiTabRows@Merci.chao.uc.js)
- Fixed the layout issue that occurred when moving pinned tabs to another window while the tab bar is scrollable.
- Fixed the visual issue when closing pinned tabs.

[**Version 4.1.2.3**](https://github.com/Merci-chao/userChrome.js/raw/3c4e92e7733abd23a720d91687ee84121b716407/MultiTabRows@Merci.chao.uc.js)
- Hides secondary tab label when `tabContentHeight` is below `30` (compact mode).
- Adjusts the tab height in split view when it is too compact.
- The default value of `checkUpdateAutoApply` has been changed to `1`, which has the same effect as `0`.

[**Version 4.1.2.2**](https://github.com/Merci-chao/userChrome.js/raw/2f2ed90bffb0d8c36ed9ad1a9e93030a4b2e7390/MultiTabRows@Merci.chao.uc.js)
- Fixed the visual issue of audio button on Firefox 115 since the last version.

[**Version 4.1.2.1**](https://github.com/Merci-chao/userChrome.js/raw/e1897daad71fb35903eb129f90f7799ae1a0bead/MultiTabRows@Merci.chao.uc.js)
- Fixed a visual bug that occurs when a tab in a split view is closing and the `tabMaxWidth` is smaller than a certain amount.
- Updates for the tab note icon in Firefox 147+.
</details>

[**Version 4.1.2**](https://github.com/Merci-chao/userChrome.js/raw/d7accbd33d613703bbf3f88bf085369b5aa43072/MultiTabRows@Merci.chao.uc.js)
- Fix
	- `tabMaxWidth` did not work on Firefox 146+.

[**Version 4.1.1**](https://github.com/Merci-chao/userChrome.js/raw/2605d71e35fe3d3811ff795695581d3d957ab54d/MultiTabRows@Merci.chao.uc.js)
- Improvement
	- Updates for Firefox 148.
- Fix
	- Padding issue for pinned tabs when enabling `pinnedTabsFlexWidth` since v4.1.

<details>
<summary>Minor Updates</summary><p></p>

[**Version 4.1.0.7**](https://github.com/Merci-chao/userChrome.js/raw/4f41b6419194e5be3883ebd9c332386573459ccd/MultiTabRows@Merci.chao.uc.js)
- Fixed an issue that may conflict with other scripts since v4.1.

[**Version 4.1.0.6**](https://github.com/Merci-chao/userChrome.js/raw/131ae1fe0a6893515a238d4e996e0346f0587e5e/MultiTabRows@Merci.chao.uc.js)
- Handles the case where `security.allow_unsafe_dangerous_privileged_evil_eval` is locked by the script loader.

[**Version 4.1.0.2**](https://github.com/Merci-chao/userChrome.js/raw/d4ba5f8d43c6e68e42ada1cd8f2108b55d7c444c/MultiTabRows@Merci.chao.uc.js)
- Tunes the sizing of group lines to achieve a better look with different values of `tabVerticalMargin`.
</details>

[**Version 4.1**](https://github.com/Merci-chao/userChrome.js/raw/915d87a20b0dbaacbb1b3ac5709dede2bc02cbd0/MultiTabRows@Merci.chao.uc.js)
- New
	- Adds `tabContentHeight`, `tabVerticalMargin`, `tabHorizontalPadding` and `tabHorizontalMargin` to control tab height and spacing. Not recommended to set narrower than the default value, as Firefox is not designed to be compact and unexpected glitches may occur. These settings may be overridden by rules in `userChrome.css` and have no effect.
- Improvements
	- Tunes the tab bar layout when it is too compact.
	- Refines update notification UI.
- Fix
	- Notification bar was placed incorrectly when  was enabled.

<details>
<summary>Minor Updates</summary><p></p>

[**Version 4.0.2.3**](https://github.com/Merci-chao/userChrome.js/raw/5b908e70e03a724c9c7bee6208ede691498e6f13/MultiTabRows@Merci.chao.uc.js)
- Updates the dependencies of settings in *about:config*.

[**Version 4.0.2.2**](https://github.com/Merci-chao/userChrome.js/raw/6fe214ec244687756c2f238c8af21a2864c1e81d/MultiTabRows@Merci.chao.uc.js)
- Refines some minor animation related to tab group.

[**Version 4.0.2.1**](https://github.com/Merci-chao/userChrome.js/raw/8b5df9cd8f39e2a19405f53d18cd87df8d7a0485/MultiTabRows@Merci.chao.uc.js)
- Follows up with the fix of Firefox bug [#1997096](https://bugzilla.mozilla.org/show_bug.cgi?id=1997096).

</details>

[**Version 4.0.2**](https://github.com/Merci-chao/userChrome.js/raw/fcc877abb73d14e2be2743d4c056ca7881d40c32/MultiTabRows@Merci.chao.uc.js)
- Fix
	- Layout problem that could occur when there were tabs with audio buttons since v4.0.

[**Version 4.0.1**](https://github.com/Merci-chao/userChrome.js/raw/03f755577005868ecb0960c77189d28d56336974/MultiTabRows@Merci.chao.uc.js)
- Fixes
	- Script was failed when newly installed.
 	- Could not move tabs between windows since v4.0.

[**Version 4.0**](https://github.com/Merci-chao/userChrome.js/raw/ea2ce83a7cbfabae30c0e3f873769b62619e2894/MultiTabRows@Merci.chao.uc.js)
- New
	- Supports the split view feature introduced in Firefox 146, which can be enabled by setting `browser.tabs.splitView.enabled` to `true`.
	- Supports for tab stacking when dragging multiple tabs. On Firefox 146, it can be enabled by setting `browser.tabs.dragDrop.multiselectStacking` to `true`. For Firefox 145 and below (including 115), a new boolean preference with that name needs to be created manually.
	- Adds `dragStackPreceding`: stack the preceding selected tabs of the dragged one. When dragging the middle tab among selected ones, the following ones of the selected tabs may move forward undesirably. Disabling this setting can avoid the issue.
	- Supports drag to pin/unpin on Firefox 115. Set `disableDragToPinOrUnpin` to `false` to enable.
	- Adds `privateBrowsingIconOnNavBar`: move the private window icon to the navigation toolbar. Not available on Firefox 115. Forcibly activated when `tabsAtBottom` is enabled.
- Changes
	- In keeping with the original design of Firefox, `spaceAfterTabs`, `spaceAfterTabsOnMaximizedWindow`, `spaceBeforeTabs` and `spaceBeforeTabsOnMaximizedWindow` now affect the spacing at the edges of the navigation toolbar when `tabsAtBottom` is enabled.
	- In keeping with the original design of Firefox, `gapAfterPinned` now defaults to `0` on Firefox 143 and above.
	- Fixes the size of New Tab button to prevent layout glitches.
- Improvements
	- Refines the behavior of tab size locking when closing tabs or collapsing tab groups.
	- Refines the dragging behavior to avoid the difficulty of moving items to the row edge in certain scenarios.
	- Updates for Firefox 147.
	- Hides the group hover preview panel when scrolling.
	- Supports `toolkit.tabbox.switchByScrolling`.
- Fixes
	- The group hover preview panel might incorrectly display when collapsing the group.
	- Scrolling was not smooth when expanding a group and the tab bar started to scroll.
	- The animation of drag-and-drop with drop indicator was missing from v3.5.
	- The tab bar could not be scrolled after using the horizontal wheel.
	- Audio button did not have a consistent appearance on pinned tabs when `pinnedTabsFlexWidth` was enabled.
	- Incorrect minimum tab width and layout glitches when setting UI density to Touch.
	- Various minor bugs and issues.

<details>
<summary>Minor Update</summary><p></p>

[**Version 3.6.1.1**](https://github.com/Merci-chao/userChrome.js/raw/c78381b0d0d5d8c95cc881021d1329f907bec051/MultiTabRows@Merci.chao.uc.js)
- Bug fix: tab sizes were unlocked unexpectedly when rows were reduced, since version 3.6.0.1.

</details>

[**Version 3.6.1**](https://github.com/Merci-chao/userChrome.js/raw/0fc2766a8e4df89944cb82088fcb2b4e69c5ccea/MultiTabRows@Merci.chao.uc.js)
- Updates for `autoCollapse`:
	- The tab bar will now only expand for the current window.
	- Prevent the tab bar expand when the address bar is focused.
	- Clicking or pressing `Esc` will now help to collapse the tab bar if it is not doing so in some rare cases.
	- Bug fix: issuse when dragging tab when there is only one row.
	- Bug fix: part of group line disappears when the tab bar is expanding.
- Fixed a minor Firefox visual bug [#1995909](https://bugzilla.mozilla.org/show_bug.cgi?id=1995909).

<details>
<summary>Minor Updates</summary><p></p>

[**Version 3.6.0.2**](https://github.com/Merci-chao/userChrome.js/raw/a3399b69e7f91e34f62a1fce4e61515c663d309e/MultiTabRows@Merci.chao.uc.js)
- Reversed some code change for the scrollbar in the previous minor update.

[**Version 3.6.0.1**](https://github.com/Merci-chao/userChrome.js/raw/6172e2fc2e47088803b839a12c2f05358a736365/MultiTabRows@Merci.chao.uc.js)
- Bug fix: resizing the window immediately after closing a tab might result in an empty row temporarily.

</details>

[**Version 3.6**](https://github.com/Merci-chao/userChrome.js/raw/f8527bad286d272b7ef74faaf1196c87a13a0329/MultiTabRows@Merci.chao.uc.js)
- Adds `pinnedTabsFlexWidthIndicator`: display an icon on pinned tabs when `pinnedTabsFlexWidth` is enabled.
- Changes the "Stop checking" option in the update notification to "Update script file directly".
- Refines the behavior of dragging a tab and pressing it to the edge of a row, to group with others on another row, or detach from a group.
- Refines the behavior of dragging tabs into or out of groups when `dragToGroupTabs` is `false`.
- Refines animations when pinned tabs are present and the tab bar is scrollable.
- Refines animations for dragging tabs while pressing them against the edge of row.
- Pauses the dragging animation when attempting to pin or unpin tabs.
- Workaround for Firefox bug [#1994643](https://bugzilla.mozilla.org/show_bug.cgi?id=1994643), which is amplified by this script.
- Bug fix: issues when enabling `pinnedTabsFlexWidth` and the pinned tab has no page icon.
- Fixed minor visual bugs.

[**Version 3.5.2**](https://github.com/Merci-chao/userChrome.js/raw/6e0aeaec8a9deb2275f00d8f2c0d4078543f2384/MultiTabRows@Merci.chao.uc.js)
- Bug fix: dragged tabs might not be moved to the intended position if it is pressed against to the edge.

[**Version 3.5.1**](https://github.com/Merci-chao/userChrome.js/raw/f8754c538d7912ac4f246594f0e99418753ce49c/MultiTabRows@Merci.chao.uc.js)
- Adds `disableDragToPinOrUnpin`: Disable tab pinning/unpinning via drag-and-drop in the same window (not available on Firefox 115). This setting will be removed if an official one is introduced.
- Prevents window dragging during tab drop animation.

[**Version 3.5**](https://github.com/Merci-chao/userChrome.js/raw/04835a0ae05f8af40aa88b2be69811d3f8d2874d/MultiTabRows@Merci.chao.uc.js)
- Updates for Firefox 145.
- Adds animation when tabs are moved to another window.
- Themes without background images can now use `nativeWindowStyle`.
- Adjust CSS variables: add `--group-label-max-width` and `--group-line-padding` on `#tabbrowser-tabs` to control the size of group label.
- Always close the menu when dragging an item from it onto the tab strip, if the menu overlaps the tab strip.
- Bug fix: background image issues when using `tabsAtBottom`.
- Bug fix: certain settings were unexpectedly disabled under specific conditions.
- Bug fix: issue occured after dragging tabs to pin or unpin them.
- Bug fix: issue occured after dragging tabs to copy them to another window.
- Bug fix: issue occured after dragging a tab group out of the window so fast.
- Minor bug fixes.
- Refined code style for better readability.

[**Version 3.4.2**](https://github.com/Merci-chao/userChrome.js/raw/d81d597c10eecb899817c42e7686eb9dde020fed/MultiTabRows@Merci.chao.uc.js)
- Bug fix: Could not drag and drop tabs when enabling `hidePinnedDropIndicator`.
- Bug fix: Tabs might have a weird jump on a newly opened window
- Bug fix: Tab close buttons did not always display or hide correctly.
- Bug fix: Layout issues with `tabsUnderControlButtons` in special cases.
- Updates for this script will no longer be notified when using older versions of Firefox (except 115).

<details>
<summary>Minor Updates</summary><p></p>

[**Version 3.4.1.3**](https://github.com/Merci-chao/userChrome.js/raw/2770e1cd7330b6ad59cddc9184ad1e967b65f7ce/MultiTabRows@Merci.chao.uc.js)
- Drag-and-drop with a drop indicator now animate.

[**Version 3.4.1.1**](https://github.com/Merci-chao/userChrome.js/raw/e07d6395a0d8c19e3a3a2cb1772106e7c95c3f99/MultiTabRows@Merci.chao.uc.js)
- Bug fix: Drop indicator is positioned incorrectly when dragging non-tab items onto the pinned tabs.
</details>

[**Version 3.4.1**](https://github.com/Merci-chao/userChrome.js/raw/537abb84e34ae05f49fee5934b0ae85ed6f1b89d/MultiTabRows@Merci.chao.uc.js)
- Bug fix: Dropping non-tab items onto the tab bar causes issues.
- Bug fix: `hideEmptyPlaceholderWhenScrolling` may not work on private windows.
- With `checkUpdateAutoApply` set to `3`, it will now also receive updates for minor changes and fixes that do not trigger notifications.

[**Version 3.4**](https://github.com/Merci-chao/userChrome.js/raw/24a669b235a4ef2eda7ffc2575e73939c68fd28d/MultiTabRows@Merci.chao.uc.js)
- Add `animateTabMoveMaxCount`: When the number of dragged tabs exceeds this value, drag animations are disabled and a drop indicator is shown instead. Minimum: `0`. If dragging too many tabs causes lag, consider lowering this value. Note: Some tab grouping operations may be unavailable, and the final drop position is determined by Firefox's native behavior, which may not behave as expected in certain scenarios.
- Add `hidePinnedDropIndicator`: Hide the indicator that appears when dragging a tab to pin it, if there are no existing pinned tabs (not available on Firefox 115).
- Streamline and improve the animation logic.
- The tab bar will appear below the bookmarks toolbar when `tabsAtBottom` is set to `2`, even if the bookmarks toolbar is set as "Only Show on New Tab".
- Improve `autoCollapse`: the tab strip now remains open while a context menu is displayed.
- Increase the default values for two delay settings for `autoCollapse`.
- Bug fix: When tab group spans multiple rows, collapsing or dragging it could be buggy in certain cases.
- Bug fix: Pressing the Esc key while dragging could cause issue.
- Bug fix: Copying multiple tabs with Ctrl key does not work reliably (Firefox bug #1987160).
- Bug fix: Tabs may scroll up when closing the last tab with keyboard shortcut.
- The script will never apply on popup windows.
- Update for Firefox 143 and 144.
- Multiple minor bug fixes.

[**Version 3.3**](https://github.com/Merci-chao/userChrome.js/raw/2094baff3cc4802583d6b6013d406929f117c67a/MultiTabRows@Merci.chao.uc.js)
- Add `pinnedTabsFlexWidth`: Make pinned tab sizing behave like normal tabs. Pinned tabs will no longer be fixed in position when the tab bar is scrollable (experimental).
- Add `checkUpdateAutoApply`: Update the script file automatically when there is a new version. `0` - never, `1` - ask, `2` - always, `3` - always and silently.
- Fix a bug where reopening a closed pinned tab causes tab functions to not work normally on Firefox 142.
- Fix minor bugs related to full screen.
- `nativeWindowStyle` will also apply on full screen.
- Refine the behavior for locking the size of the tab bar.
- Minor bug fix.

[**Version 3.2.1**](https://github.com/Merci-chao/userChrome.js/raw/ff2876589433550df6128c3091a1cd51fb17e8b7/MultiTabRows@Merci.chao.uc.js)
- Bug fix: Tabs occasionally exhibit strange jittering during animation.
- Bug fix: "Drag to create group" sometimes doesn't behave smoothly.
- Bug fix: Dragging an open group doesn't behave smoothly since the previous version.
- Update for Firefox 143.

[**Version 3.2**](https://github.com/Merci-chao/userChrome.js/raw/950eb48e30775f8f8656f71ddcc68a88020919b3/MultiTabRows@Merci.chao.uc.js)
- Add `justifyCenter`: Justify tabs to the center horizontally: `0` - never, `1` - when there is only one row, `2` - always. Behaviors such as closing tabs and collapsing tab groups may differ slightly when tabs are centered.
- Add `scrollButtonsSize`: The size (in pixels) of the scroll buttons during dragging. Minimum: `2`; the maximum is limited to half the tab height.
- Update for Firefox 143.
- Fix the problem that cannot drag tabs onto the bookmarks toolbar in some cases.
- Bug fixes.

[**Version 3.1**](https://github.com/Merci-chao/userChrome.js/raw/9401e40c4c7b7d4ec9338a81750dfb89210f9438/MultiTabRows@Merci.chao.uc.js)
- Add `autoCollapse` and related settings: tabs will collapse to a single row when the cursor is not hovering. On Firefox 115, `layout.css.has-selector.enabled` is required. (experimental)
- Add `tabsAtBottom`: position the tab bar beneath `1` - the navigation toolbar, `2` - the bookmarks toolbar. Not available on Firefox 115.
- Add `hideDragPreview`: hide the drag preview during a drag interaction. Valid values are: `0` (never), `1` (tab groups only), `2` (tabs only), `3` (both).
- Add `animationDuration`: duration in milliseconds (valid range: `0` - `1000`). Note: Lengthy animations could strain system performance.
- Add `tabMaxWidth`: max width of tabs. Please use `browser.tabs.tabMinWidth` for the min width.
- Display the scroll up/down buttons when dragging, set `hideScrollButtonsWhenDragging` to `true` to hide it.
- When all tabs in a tab group are dragged, the group now remains until the tabs are dropped.
- Update for Firefox 142.
- Fix a glitch when dragging tab to the top/bottom edge to scroll.
- Fix display issue with some themes.
- `compactControlButtons` is always available on Windows 11 now.
- Minor bug-fixes.

[**Version 3.0**](https://github.com/Merci-chao/userChrome.js/raw/45cbb07d406c1ae9c53c100533836c8c008f60bb/MultiTabRows@Merci.chao.uc.js)
- Add full support for tab groups.
- Introduce animations for various tab-related actions.
- Add the `dragToGroupTabs` option to enable or disable tab grouping when dragging tabs over another.
- Add the `dynamicMoveOverThreshold` option to make tab-dragging movement smoother in certain scenarios.
- Add the `nativeWindowStyle` option to display the system-native theme style on the tab bar (e.g. effects from DWM tools).
- Update for Firefox 141.
- Bug fixes and improvements.
 
[**Version 2.6**](https://github.com/Merci-chao/userChrome.js/raw/8482a3baaa85b59ac68fbbd604d98cc36e5480a0/MultiTabRows@Merci.chao.uc.js)
- Fix layout problem when there are some audio playing/blocked/muted tabs.
- Fix layout problem when UI density is `Touch`.

[**Version 2.5.1**](https://github.com/Merci-chao/userChrome.js/raw/29c6c200b979bde17232b9eb231c0b2cc57b8d69/MultiTabRows@Merci.chao.uc.js)
- Fix a bug that can't drop non-tab things onto the tab bar since the previous version.

[**Version 2.5**](https://github.com/Merci-chao/userChrome.js/raw/a3a0b4f574821a9c7b85441f15d8e921c8d87e19/MultiTabRows@Merci.chao.uc.js)
- Improve the experience of dragging non-adjacent tabs.
- Add check-update feature. Change `checkUpdateFrequency` to how often (days) you want, disable it by setting `checkUpdate` to `0`.

[**Version 2.4**](https://github.com/Merci-chao/userChrome.js/raw/39998cf614f7ba2abd0933e72a0628009afd608c/MultiTabRows@Merci.chao.uc.js)
- Update for Firefox 138.
- Improvements and bug-fixings for tab dragging animation.

[**Version 2.3.5.1**](https://github.com/Merci-chao/userChrome.js/raw/bcbd6da374d913b17ccb0a59e4d4179d5ab53839/MultiTabRows@Merci.chao.uc.js)
- Bug fix: not working on Firefox 115

[**Version 2.3.5**](https://github.com/Merci-chao/userChrome.js/raw/1258248ebcfcea275df749bfed7ba3dc1124dc5c/MultiTabRows@Merci.chao.uc.js)
- Update for Firefox 137.

[**Version 2.3.4.2**](https://github.com/Merci-chao/userChrome.js/raw/ea0d771e6e4b0bea68ce81b1e59a16c4710fc34a/MultiTabRows@Merci.chao.uc.js)
- Bug fix: tabs cannot be dragged to the first row in a special case.

[**Version 2.3.3**](https://github.com/Merci-chao/userChrome.js/raw/14387581e5fee5898182738e0e37bc53cec6a025/MultiTabRows@Merci.chao.uc.js)
- Fix several bugs that occur when the window is too narrow and only one scrolling row is allowed to show.

[**Version 2.3.2.3**](https://github.com/Merci-chao/userChrome.js/raw/636331c8b2b31f3688c96f5dcba197b0bea599e9/MultiTabRows@Merci.chao.uc.js)
- Update for Firefox 136.

[**Version 2.3.1**](https://github.com/Merci-chao/userChrome.js/raw/c901f71a1b61851e8d1782184a39b75caefe1572/MultiTabRows@Merci.chao.uc.js)
- Update for the native tab groups feature.
- Fix a visual glitch when moving the selected pinned tabs together and the tab bar is scrollable.

[**Version 2.2**](https://github.com/Merci-chao/userChrome.js/raw/f16a647ba27288eaf6b3aadbed0b5418c1866cbe/MultiTabRows@Merci.chao.uc.js)
- Update the appearance of the scrollbar on Windows 11.
- Bug fix: layout may break when the display scaling is not 100%.
- Bug fix: tabs keep bouncing in some circumstances.

[**Version 2.1.3.1**](https://github.com/Merci-chao/userChrome.js/raw/af7757559d7549297640572070099897bcf87734/MultiTabRows@Merci.chao.uc.js)
- Bug fix: tabs keep bouncing in some spacial cases, typically happens when there are many pinned tabs.
- `tabsUnderControlButtons` is forced to be `0` now when tab groups is enabled (`browser.tabs.groups.enabled` is `true`).

[**Version 2.1.2**](https://github.com/Merci-chao/userChrome.js/raw/1983caf3eee3844a5d0e0a28e95580ef23d128ff/MultiTabRows@Merci.chao.uc.js)
- Fix a bug since version 2.1: buttons before tabs cannot be clicked when there is only one row.

[**Version 2.1.1**](https://github.com/Merci-chao/userChrome.js/raw/c3f78eee83c336425402eaec9df7e9f8a70508eb/MultiTabRows@Merci.chao.uc.js)
- Fixed a bug where tabs kept bouncing in some cases.

[**Version 2.1**](https://github.com/Merci-chao/userChrome.js/raw/3f24205a522a586451683d49625c42b897df8bba/MultiTabRows@Merci.chao.uc.js)
- Improve the behavior when closing tabs.

[**Version 2.0.1**](https://github.com/Merci-chao/userChrome.js/raw/4893ce6eac6d5df54af6c0eea51561110249a17d/MultiTabRows@Merci.chao.uc.js)
- Bug fix: Changing settings or theme when there are multiple windows could cause Firefox to lag or freeze.

[**Version 2.0**](https://github.com/Merci-chao/userChrome.js/raw/0ac08cc86ba14d0db05d618163b84892560594f3/MultiTabRows@Merci.chao.uc.js)
- Implement `tabsUnderControlButtons = 2` (default).
- Add new settings: `floatingBackdropClip`, `floatingBackdropBlurriness`, `floatingBackdropOpacity`, `hideEmptyPlaceholderWhenScrolling`.
- Change `scrollbarTrackColor` and `scrollbarThumbColor` default value to `auto`.
- Settings are applied immediately.
- Better scrolling experience on tabs.
- Support Firefox 134.
- Various improvements and bug fixes.

[**Version 1.0**](https://github.com/Merci-chao/userChrome.js/raw/6156d334bffb877a85d8561bb401c620d3209304/MultiTabRows@Merci.chao.uc.js)
- First release.
</details>

## Troubleshooting
If the script does not run as expected, please check the following points:

1. Make sure you are using the latest version of Firefox:
   - Click the Firefox menu (☰);
   - Choose *Help and Report* → *About Firefox*;
   - Ensure the version number matches the [latest one](https://www.firefox.com/firefox/releasenotes).
   - If not, [install the latest version](https://www.firefox.com/download).

2. Make sure you are using the latest version of the script loader and that it is working properly:
   - If unsure, follow the [installation steps](#installation) to install/re-install the latest version.
   - If you don't know which loader you are using, just choose your preferred one to overwrite and install.

3. Make sure you are using the latest version of Multi Tab Rows and that it is loaded properly:
   - Open *about:config*, search `userChromeJS.multiTabRows@Merci.chao.currentVersion`;
   - Ensure the version number matches the [latest one](#changelog).
   - If not, update to the [latest version](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/MultiTabRows@Merci.chao.uc.js) (right-click and save as);

4. Check for conflicts:
   - If updating everything still doesn't work, install the script loader and script on a [new clean Firefox profile](https://support.mozilla.org/kb/profile-manager-create-and-remove-firefox-profiles).
   - If the script works fine in a new profile, check if there are any `*.uc.js` or styles in `userChrome.css` causing the problem.
   <p>📝 Depends on your OS settings, file extensions may be hidden by default. For example, <code>*.uc.js</code> and <code>userChrome.css</code> will be displayed as <code>*.uc</code> and <code>userChrome</code> only. You can right-click on the file and select <em>Properties</em> to check its file type and extension.</p>

5. If it still does not work:
   - Take a screen recording (recommended) or screenshot of the problem in the new clean profile, and provide the steps of reproduction [here](https://github.com/Merci-chao/userChrome.js/discussions/new?category=q-a).

## Won't Fixed Compatibility Issues
- Other tab related scripts, styles, and legacy extensions (e.g. *Tab Mix Plus*)
- Firefox Nightly
- Previous versions of Firefox (excluding ESR versions)
- Other Firefox-based derivative browsers
- Vertical tabs, obviously

---

# [History Submenus II](https://github.com/Merci-chao/userChrome.js/blob/main/HistorySubmenus2@Merci.chao.uc.js)
Add sub-menus to History Menu for previous days' history. [Add-on Page (web archive)](https://web.archive.org/web/20181102024750/https://addons.mozilla.org/en-US/firefox/addon/history-submenus-2/)

![screenshot](https://web.archive.org/web/20181007203210if_/https://addons.cdn.mozilla.net/user-media/previews/full/134/134638.png?modified=1530208752) 
![screenshot](https://web.archive.org/web/20181007203207if_/https://addons.cdn.mozilla.net/user-media/previews/full/63/63969.png?modified=1530208752)

## Settings
There is no setting panel and you need to open *about:config* and search for the prefix `extensions.HistorySubmenus2@Merci.chao.`.

| Name | Description |
| ------------- | ------------- |
| `checkUpdate` | Check for a new version of this script when Firefox starts up or opens new windows. Set it to `1` or larger to enable or `0` to disable. The value will be updated with the last checking time. <br><b>💡 Enabling it is strongly recommended, as outdated scripts are unlikely to function properly on newer versions of Firefox.</b> |
| `checkUpdateAutoApply` | Update the script file automatically when there is a new version:<ul><li>`1` - never</li><li>`2` - always</li><li>`3` - always and silently</li></ul> |
| `checkUpdateFrequency` | How often to check for new versions (days). Minimum: `1`. |
| `dateFormat` | The format of the name of sub-menus.|
| `submenuCount` | Count of sub-menus.|
| `historyCount` | Count of items listing directly in the History menu.|

## Changelog
📥 [Download the Latest Version](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/HistorySubmenus2@Merci.chao.uc.js) (right-click and save as)

[**Version 2026-12-30**](https://github.com/Merci-chao/userChrome.js/raw/f4f30c448f01eea1d666082debbc30a43626aaa5/HistorySubmenus2%40Merci.chao.uc.js)
- Fixed issue [#20](https://github.com/Merci-chao/userChrome.js/issues/20).

[**Version 2026-12-09**](https://github.com/Merci-chao/userChrome.js/raw/fb2610f1a2c74b171100c519f56c33199a5fa544/HistorySubmenus2%40Merci.chao.uc.js)
- Updated for Firefox 164.

[**Version 2026-05-06**](https://github.com/Merci-chao/userChrome.js/raw/a6c1cf1ca95ad2535edac611efdef41a78adeaa3/HistorySubmenus2%40Merci.chao.uc.js)
- Settings changes now take effect immediately.
- No longer relies on `security.allow_unsafe_dangerous_privileged_evil_eval` being enabled. Please reset it to `false` if it is not needed for other scripts.

[**Version 2026-05-04-1**](https://github.com/Merci-chao/userChrome.js/raw/f2f62fafc822d003c21e826a8cd6f314735154cd/HistorySubmenus2%40Merci.chao.uc.js)
- Update for Firefox 152.

[**Version 2026-05-04**](https://github.com/Merci-chao/userChrome.js/raw/ed561f60c44227f176847cb224f5f08bf71c5bb5/HistorySubmenus2%40Merci.chao.uc.js)
- Improve compatibility with some script loaders.

[**Version 2025-08-14**](https://github.com/Merci-chao/userChrome.js/raw/ed74f043645ef8c91211aaf5f593ee2bc536fe0d/HistorySubmenus2%40Merci.chao.uc.js)
- Update for Firefox 143.
- Add check update feature.

---

# [Page Title in URL Bar](https://github.com/Merci-chao/userChrome.js/blob/main/PageTitle@Merci.chao.uc.js)
Show page title in the address bar. [Add-on Page (web archive)](https://web.archive.org/web/20181101232504/https://addons.mozilla.org/en-US/firefox/addon/page-title/)

![screenshot](https://web.archive.org/web/20181009205610if_/https://addons.cdn.mozilla.net/user-media/previews/full/165/165890.png?modified=1530208887)

## Settings
Open *about:config* and search for the prefix `extensions.PageTitle@Merci.chao.`.

📝 Settings will apply to new windows.

| Name | Description |
| ------------- | ------------- |
| `checkUpdate` | Check for a new version of this script when Firefox starts up or opens new windows. Set it to `1` or larger to enable or `0` to disable. The value will be updated with the last checking time. <br><b>💡 Enabling it is strongly recommended, as outdated scripts are unlikely to function properly on newer versions of Firefox.</b> |
| `checkUpdateAutoApply` | Update the script file automatically when there is a new version:<ul><li>`1` - never</li><li>`2` - always</li><li>`3` - always and silently</li></ul> |
| `checkUpdateFrequency` | How often to check for new versions (days). Minimum: `1`. |
| `decodeHashAndSearch` | Decode the hash and the query part, e.g. `/index.html#hello%20world` to `/index.html#hello world`. |
| `formattingEnabled` | Highlight the domain (only when `showDomain` is `false`). |
| `hideWww` | Hide the `www` sub-domain. |
| `highlightIdentityBox` | Add a background for identity box (only when `showDomain` is `true`). |
| `showDomain` | Display the domain nearby the lock icon. |
| `showSubTitle` | Display the URL path after the page title. |
| `showUnicodeDomain` | Display the Unicode characters in domain. |
| `showUriOnHover` | Display the URL temporarily when mouse hovering. |

## Changelog
📥 [Download the Latest Version](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/PageTitle@Merci.chao.uc.js) (right-click and save as)

[**Version 2026-12-09**](https://github.com/Merci-chao/userChrome.js/raw/0ae6fa2733fab329129612ad7c3e1df0881624b4/PageTitle%40Merci.chao.uc.js)
- Updated for Firefox 164.

[**Version 2026-10-14**](https://github.com/Merci-chao/userChrome.js/raw/b7686f9bfbbcd3cc45d507e76203a26a9a2f5c0a/PageTitle%40Merci.chao.uc.js)
- Update for Firefox 160.

[**Version 2026-09-07**](https://github.com/Merci-chao/userChrome.js/raw/c9d0de72354e98e43c0799ad3a5cc3a63119e194/PageTitle%40Merci.chao.uc.js)
- Fixed a bug where the search bar might be wrongly targeted.

[**Version 2026-07-14**](https://github.com/Merci-chao/userChrome.js/raw/3d653904e81287d5123e2a8a7ef3c64f9df9a587/PageTitle%40Merci.chao.uc.js)
- Update for Firefox 154.
- Fixed an issue where the corners of text were cut off.

[**Version 2026-06-17**](https://github.com/Merci-chao/userChrome.js/raw/47d3a4b9c2cbfc539be1112c5d623068b585978b/PageTitle%40Merci.chao.uc.js)
- Update for Firefox 153.

[**Version 2026-05-04-1**](https://github.com/Merci-chao/userChrome.js/raw/e17abacd2975c2b71b912702f69112c206fdb92f/PageTitle%40Merci.chao.uc.js)
- Update for Firefox 152.

[**Version 2026-05-04**](https://github.com/Merci-chao/userChrome.js/raw/9a0ee009101ca89dd15188677e51731e7bff79f5/PageTitle%40Merci.chao.uc.js)
- Improve compatibility with some script loaders.

[**Version 2026-04-16**](https://github.com/Merci-chao/userChrome.js/raw/1d73ef36bd4e4ca88f5106560d66b752ea45bf29/PageTitle%40Merci.chao.uc.js)
- Update for Firefox 151.

[**Version 2026-01-09**](https://github.com/Merci-chao/userChrome.js/raw/cff7e5f0cc0f930ee3216790876fe8b8da827321/PageTitle%40Merci.chao.uc.js)
- Fix minor layout issues according to the Trust Panel.

[**Version 2025-12-16**](https://github.com/Merci-chao/userChrome.js/raw/0a74ea21813d6fb5aa4c24b583c5850ad3fad64c/PageTitle%40Merci.chao.uc.js)
- Add `showUnicodeDomain`: display the Unicode characters in domain. 

[**Version 2025-12-12**](https://github.com/Merci-chao/userChrome.js/raw/dfcd52a73eb79e9e9a7db2b5d2a25872d4c736e7/PageTitle%40Merci.chao.uc.js)
- Support Trust Panel feature.
- Update the update-checking feature.
- Add `checkUpdateAutoApply`: update the script file automatically when there is a new version, `1` - never, `2` - always, `3` - always and silently.

[**Version 2025-11-28**](https://github.com/Merci-chao/userChrome.js/raw/6d6b2481f653efee2432134088713fc70729bf81/PageTitle%40Merci.chao.uc.js)
- Update for Firefox 147.

[**Version 2025-11-16-01**](https://github.com/Merci-chao/userChrome.js/raw/1a5106bb79819ce02b7b23d58e1e1cff8ace156e/PageTitle%40Merci.chao.uc.js)
- Update for Firefox 147.

[**Version 2025-09-09**](https://github.com/Merci-chao/userChrome.js/raw/cb188806fef8b365d8761ad2609a59055ac885e6/PageTitle%40Merci.chao.uc.js)
- Add check update feature.

---

# [Semi-Full Screen / Toolbar Auto-Hide](https://github.com/Merci-chao/userChrome.js/blob/main/SemiFullScreen@Merci.chao.uc.js)
Full screen with keeping your task bar visible, or hide the toolbars when not maximized. [Add-on Page (web archive)](https://web.archive.org/web/20181102230042/https://addons.mozilla.org/en-US/firefox/addon/semi-full-screen/)

> [!WARNING]
> This version of Semi-Full Screen is not tested on Mac OS and Ubuntu (Linux). It is probably glitchy or simply doesn't work at all.

![screenshot](https://web.archive.org/web/20181013030904if_/https://addons.cdn.mozilla.net/user-media/previews/full/173/173740.png?modified=1530209326)

## Hotkeys
| Hotkey<br>(`⤢` - Full Screen Button) | Function |
| ------------- | ------------- |
| `F11` or `⤢` | Hide the toolbars and enter picture-in-picture mode. |
| `Ctrl`+`F11` or `Ctrl`+`⤢` | Maximize the window and enter semi-full screen mode, taskbar and sidebar (if any) will keep visible. |
| `Shift`+`F11` or `Shift`+`⤢` | Enter normal full screen mode. |

## Settings
Open *about:config* and search for the prefix `extensions.SemiFullScreen@Merci.chao.`.

> [!NOTE]
> Settings will apply to new windows.

| Name | Description |
| ------------- | ------------- |
| `autoHideToolbarDelay` | The delay (in milliseconds) before auto-hiding the toolbar when the mouse has left the window edge and hasn't re-entered. |
| `checkUpdate` | Check for a new version of this script when Firefox starts up or opens new windows. Set it to `1` or larger to enable or `0` to disable. The value will be updated with the last checking time. <br><b>💡 Enabling it is strongly recommended, as outdated scripts are unlikely to function properly on newer versions of Firefox.</b> |
| `checkUpdateAutoApply` | Update the script file automatically when there is a new version:<ul><li>`1` - never</li><li>`2` - always</li><li>`3` - always and silently</li></ul> |
| `checkUpdateFrequency` | How often to check for new versions (days). Minimum: `1`. |
| `reverse` | Use `F11` for semi-full screen and `Ctrl + F11` for picture-in-picture.|

## Changelog
📥 [Download the Latest Version](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/SemiFullScreen@Merci.chao.uc.js) (right-click and save as)

**Version 2026-12-09**
- Updated for Firefox 164.

**Version 2026-07-15**
- Update for Firefox 154.

**Version 2026-05-04**
- Improve compatibility with some script loaders.

**Version 2025-08-24**
- Restore missing window border on Windows 7 and 8.
- Add `autoHideToolbarDelay`: The delay (in milliseconds) before auto-hiding the toolbar when the mouse has left the window edge and hasn't re-entered.

**Version 2025-08-20**
- Not hiding the dragging spaces on no-tab bar mode.

**Version 2025-08-16**
- Fix unintentional space on the tab bar.
- Add check update feature.

---

# [Float Toolbars in Full Screen](https://github.com/Merci-chao/userChrome.js/blob/main/FloatToolbarsInFullScreen@Merci.chao.uc.js)
Float the toolbars over the page in full screen mode, instead of making the web page jumpy when the toolbars showing / hiding. [Add-on Page (web achive)](https://web.archive.org/web/20181017035437/https://addons.mozilla.org/en-US/firefox/addon/float-toolbars-in-full-screen/)

**CAUTION: This version of Float Toolbars in Full Screen is not tested on Mac OS and Ubuntu (Linux). It is probably glitchy or simply doesn't work at all.**

![screenshot](https://web.archive.org/web/20181012014653if_/https://addons.cdn.mozilla.net/user-media/previews/full/180/180636.png?modified=1530209532)

## Settings
Open *about:config* and search for the prefix `FloatToolbarsInFullScreen@Merci.chao.`.

> [!NOTE]
> Settings will apply to new windows.

| Name | Description |
| ------------- | ------------- |
| `checkUpdate` | Check for a new version of this script when Firefox starts up or opens new windows. Set it to `1` or larger to enable or `0` to disable. The value will be updated with the last checking time. <br><b>💡 Enabling it is strongly recommended, as outdated scripts are unlikely to function properly on newer versions of Firefox.</b> |
| `checkUpdateAutoApply` | Update the script file automatically when there is a new version:<ul><li>`1` - never</li><li>`2` - always</li><li>`3` - always and silently</li></ul> |
| `checkUpdateFrequency` | How often to check for new versions (days). Minimum: `1`. |

## Changelog
📥 [Download the Latest Version](https://github.com/Merci-chao/userChrome.js/raw/refs/heads/main/FloatToolbarsInFullScreen@Merci.chao.uc.js) (right-click and save as)

**Version 2026-12-09**
- Updated for Firefox 164.

**Version 2026-10-05**
- Update for Nova.

**Version 2026-07-29**
- Fixes
	- Could not exit full screen mode through the Firefox menu.
	- Missing theme background image when enabling Nova.
	- Toolbars might not hide when the cursor hovered over the browser content.

**Version 2026-05-04**
- Improve compatibility with some script loaders.

**Version 2025-08-16**
- Now the tab bar will show the native window style in full screen.
- Add check update feature.

---

# [undoCloseTab.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/undoCloseTab.uc.js)
Display the Undo Close Tabs, Recently Closed Tabs, Recently Closed Windows and Restore Previous Session at the tab bar right-click menu.

---

# [lockBookmarksDefaultLocation.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/lockBookmarksDefaultLocation.uc.js)
Lock the location of newly added bookmarks, preventing it from being changed by Firefox. 

Before applying this script, click the Star button in the address bar to create a new bookmark, and set the folder as the default location.

---

# [restart-button.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/restart-button.uc.js)
Restart Firefox by middle-clicking on the Exit button in Application menu.

---

# [autoTitleBar@Merci.chao.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/autoTitleBar%40Merci.chao.uc.js)
Display the title bar on mouseover at the top edge; hide it when hovering over page content.

---

# [showScrollbarInMenus.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/showScrollbarInMenus.uc.js)
Display scrollbar for long menus (Bookmarks menu, for instance), instead of arrows at the top and bottom.

---

# [BookmarksMenuItemIconClickable@Merci.chao.uc.js](https://github.com/Merci-chao/userChrome.js/blob/main/showScrollbarInMenus.uc.js)
Clicking the bookmark icon in the Bookmarks Menu and Bookmarks Toolbar opens it in a new tab and keeps the menu open.
