<h1><a class="anchor" href="#idm-activation-script" id="user-content-idm-activation-script"></a>IDM Activation Script</h1>
<hr>
<h3><a class="anchor" href="#activation" id="user-content-activation"></a>Activation:</h3>
<hr>
<ul>
<li>
<p>This script applies the registry lock method to activate the Internet Download Manager (IDM).</p>
</li>
<li>
<p>This method requires Internet at the time of activation.</p>
</li>
<li>
<p>IDM updates can be installed directly without having to activate again.</p>
</li>
<li>
<p>After the activation, if in some cases, the IDM starts to show an activation nag screen,
then just run the activation option again.</p>
</li>
</ul>
<hr>
<h3><a class="anchor" href="#reset-idm-activation--trial" id="user-content-reset-idm-activation--trial"></a>Reset IDM Activation / Trial:</h3>
<hr>
<ul>
<li>
<p>The Internet Download Manager provides 30 days trial period, you can use this script to
reset this Activation / Trial period whenever you want.</p>
</li>
<li>
<p>This option also can be used to restore status if in case the IDM reports a fake serial
key and other similar errors.</p>
</li>
</ul>
<hr>
<h3><a class="anchor" href="#os-requirement-windows-7-8-81-10--11" id="user-content-os-requirement-windows-7-8-81-10--11"></a>OS requirement: Windows 7, 8, 8.1, 10 &amp; 11</h3>
<hr>
<h2><a class="anchor" href="#how-to-use-it" id="user-content-how-to-use-it"></a>How to use it?</h2>
<h3><a class="anchor" href="#powershell" id="user-content-powershell"></a>PowerShell</h3>
<p>On Windows 10/11, right-click on the windows start menu and select PowerShell or Terminal.</p>
<p>Copy-paste the below code and press enter:</p>
<div class="markdown-code-block"><pre><code class="hljs hljs-">iex(irm is.gd/idm_reset)
</code></pre><div class="markdown-code-block-copy-btn"></div><div class="ui popup left center transition hidden" style="inset: 4.5px 35.6px auto auto;"><div class="markdown-code-block-copy-tip tip-state">Click copy</div></div></div>
<p>or</p>
<div class="markdown-code-block"><pre><code class="hljs hljs-">iwr -useb https://raw.githubusercontent.com/lstprjct/IDM-Activation-Script/main/IAS.ps1 | iex
</code></pre><div class="markdown-code-block-copy-btn"></div></div>
<p>You will see the activation options, and follow onscreen instructions.</p>
<p>That's all.</p>
<hr>
<ul>
<li>Project is supported only for Windows 7/8/8.1/10/11 and their Server equivalent.</li>
</ul>
<hr>
<h3><a class="anchor" href="#--advanced-info" id="user-content---advanced-info"></a>- Advanced Info:</h3>
<hr>
<ul>
<li>To add a custom name in IDM license info, edit line number 5 in the script file.</li>
<li>For activation in unattended mode, run the script with /act parameter.</li>
<li>For reset in unattended mode, run the script with /res parameter.</li>
<li>To enable silent mode with the above two methods, run the script with /s parameter.</li>
</ul>
<p>Possible accepted values,</p>
<p>"IAS_xxxxxxxx.cmd" /act
"IAS_xxxxxxxx.cmd" /res
"IAS_xxxxxxxx.cmd" /act /s
"IAS_xxxxxxxx.cmd" /res /s</p>
<hr>
