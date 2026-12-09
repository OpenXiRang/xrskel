<div align="center">

<h1>xrskel</h1>

<a href="https://github.com/OpenXiRang/xrspec"><img alt="spec" src="https://img.shields.io/badge/spec-v2.0.0-4C6A92?style=flat-square"></a>
<a href="LICENSE-MIT"><img alt="MIT" src="https://img.shields.io/badge/MIT-5E81AC?style=flat-square"></a>
<a href="LICENSE-APACHE"><img alt="Apache-2.0" src="https://img.shields.io/badge/Apache--2.0-6D8CB5?style=flat-square"></a>
<a href="LICENSE-MULAN"><img alt="MulanPSL-2.0" src="https://img.shields.io/badge/MulanPSL--2.0-8FC6D6?style=flat-square"></a>

<sub>Repository scaffolding templates for OpenXiRang IP blocks, libraries, SoC assemblies, and physical target providers.</sub>

</div>

<hr>

<h3>Templates</h3>

<div align="center">
<table>
<tr><th align="center" valign="middle"><small>Template</small></th><th align="center" valign="middle"><small>Target</small></th></tr>
<tr><td align="center" valign="middle"><small><code>ip/regmap</code></small></td><td align="center" valign="middle"><small>Bluespec peripheral IP with generated register map and APB4 wrapper</small></td></tr>
<tr><td align="center" valign="middle"><small><code>ip/plain</code></small></td><td align="center" valign="middle"><small>Bluespec IP without an external register interface</small></td></tr>
<tr><td align="center" valign="middle"><small><code>ip/blackbox</code></small></td><td align="center" valign="middle"><small>Foreign RTL wrapper integrating external Verilog/SystemVerilog modules</small></td></tr>
<tr><td align="center" valign="middle"><small><code>lib</code></small></td><td align="center" valign="middle"><small>Shared Bluespec interface and utility library package</small></td></tr>
<tr><td align="center" valign="middle"><small><code>asm</code></small></td><td align="center" valign="middle"><small>SoC assembly manifest connecting existing IPs over a bus fabric</small></td></tr>
<tr><td align="center" valign="middle"><small><code>target</code></small></td><td align="center" valign="middle"><small>Physical target provider implementing TechABI sockets and PriceABI tables</small></td></tr>
</table>
</div>

<hr>

<h3>Usage</h3>

```console
$ ran new mytimer -t ip/regmap
$ ran new mysoc -t asm
```

<hr>

<h3>License</h3>

Licensed under [MIT](LICENSE-MIT), [Apache-2.0](LICENSE-APACHE), or [MulanPSL-2.0](LICENSE-MULAN).
