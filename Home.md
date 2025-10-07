<html>
<body>
<!--StartFragment--><html><head></head><body><h1>USB Ware Wiki</h1>
<p>Welcome to the <strong>USB Ware Wiki</strong>, your guide to understanding, configuring, and extending the USB Ware firmware.</p>
<hr>
<h2>Overview</h2>
<p><strong>USB Ware</strong> is a web-controlled USB HID firmware designed for ESP32-S2/S3 boards. It allows users to trigger keyboard/mouse actions, educational Python demos, and fun payloads (like Rickrolls) directly through a Wi-Fi-hosted control panel.</p>
<p>It demonstrates:</p>
<ul>
<li>
<p>How web interfaces can interact with HID devices.</p>
</li>
<li>
<p>Safe scripting and file automation concepts.</p>
</li>
<li>
<p>The importance of understanding USB security and ethical hacking principles.</p>
</li>
</ul>
<blockquote>
<p>⚠️ Use only in a controlled, offline, or consented environment. This project is for education and cybersecurity research <strong>only</strong>.</p>
</blockquote>
<hr>
<h2>System Architecture</h2>
<h3>Components</h3>

File | Purpose
-- | --
latest_release.ino | Main Arduino sketch that initializes Wi‑Fi, DNS, and the web server. Handles form requests and triggers HID payloads.
Configs.h | Contains global configuration, HTML web UI, and AP/network parameters.
USB_Tools.h | Implements HID functions (keyboard/mouse), payloads, and Python script logic.


<hr>
<h2>Learning Focus</h2>
<p>This firmware demonstrates:</p>
<ul>
<li>
<p>How <strong>USB HID injection</strong> works at a low level.</p>
</li>
<li>
<p>How to <strong>safely sandbox scripts</strong> for security testing.</p>
</li>
<li>
<p>How to <strong>serve and process forms</strong> with ESP32 web servers.</p>
</li>
<li>
<p>How to <strong>embed full HTML pages</strong> in C headers.</p>
</li>
</ul>
<hr>
<h2>Future Improvements</h2>
<ul>
<li>
<p>Add authentication for the web UI.</p>
</li>
<li>
<p>Add new payload categories (system info, diagnostics, custom DuckyScript).</p>
</li>
<li>
<p>Integrate SPIFFS to load external payloads dynamically.</p>
</li>
<li>
<p>Include status LEDs and sound feedback.</p>
</li>
<li>
<p>Add serial debug console for advanced logging.</p>
</li>
</ul>
<hr>
<h2>License</h2>
<pre><code>MIT License
Copyright (c) &lt;2025&gt; dfyR433
</code></pre>
<hr>
</body>
</body>
</html>