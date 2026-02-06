<html><head></head><body><h1>Installing Media Metadata Surgery on Termux (Android)</h1><p>Media Metadata Surgery supports Android (Termux) via <strong>local Go build</strong>.</p><p>PyPI wheels bundle a Go binary built for <strong>Linux (glibc)</strong>, which is <strong>not compatible</strong> with Android’s <strong>bionic libc</strong>. Because of this, installing via <code inline="">pip</code> on Termux is not supported.</p><p>This page documents the correct and recommended installation method for Termux users.</p><hr><h2>Requirements</h2><ul><li><p>Termux</p></li><li><p>Go <strong>1.20 or newer</strong></p></li></ul><p>Install Go if it is not already present:</p><pre><code class="language-bash">pkg install golang
</code></pre><hr><h2>Installation Steps</h2><h3>1. Clone the repository</h3><pre><code class="language-bash">git clone https://github.com/ankit-chaubey/media-metadata-surgery
cd media-metadata-surgery
</code></pre><hr><h3>2. Build the Go binary</h3><p>⚠️ Do <strong>not</strong> name the output <code inline="">surgery</code> inside the repository. The project already contains a <code inline="">surgery/</code> directory for the Python package, which will cause a name collision.</p><pre><code class="language-bash">go build -o surgery-bin ./cli
chmod +x surgery-bin
</code></pre><p>This produces a native Android-compatible binary.</p><hr><h3>3. Install into PATH</h3><pre><code class="language-bash">mv surgery-bin $PREFIX/bin/surgery
</code></pre><p>Verify installation:</p><pre><code class="language-bash">which surgery
</code></pre><p>Expected output:</p><pre><code class="language-text">/data/data/com.termux/files/usr/bin/surgery
</code></pre><hr><h3>4. Run</h3><pre><code class="language-bash">surgery view image.jpg
</code></pre><hr><h2>Important Notes</h2><ul><li><p>❌ Do <strong>not</strong> use <code inline="">pip install surgery</code> on Termux</p></li><li><p>❌ Do <strong>not</strong> use <code inline="">pip install -e .</code></p></li><li><p>❌ Do <strong>not</strong> mix the Python launcher with the Go binary</p></li><li><p>✅ Termux is supported via <strong>Go source build only</strong></p></li></ul><hr><h2>Platform Support Summary</h2>
Platform | Installation Method
-- | --
Linux (desktop) | pip install surgery
macOS / Windows | Planned (universal downloader)
Android / Termux | Local Go build
Other / Unsupported platforms | Local Go build

<hr><h2>Unsupported Platforms</h2><p>If you are on a platform where prebuilt binaries are not available (for example: BSD variants, niche architectures, or custom environments), Media Metadata Surgery can still be used by building from source.</p><h3>Recommended approach</h3><p>Build the Go binary locally and install it into your system PATH.</p><pre><code class="language-bash">git clone https://github.com/ankit-chaubey/media-metadata-surgery
cd media-metadata-surgery
go build -o surgery-bin ./cli
chmod +x surgery-bin
mv surgery-bin /usr/local/bin/surgery
</code></pre><p>Adjust the destination path (<code inline="">/usr/local/bin</code>) as needed for your system.</p><h3>Notes</h3><ul><li><p>The Python package is intended for supported desktop platforms only</p></li><li><p>Unsupported platforms should rely on <strong>native Go builds</strong></p></li><li><p>This ensures maximum compatibility and avoids runtime issues</p></li></ul><h2>Future Plans</h2><p>A universal runtime downloader is planned for a future release. This will allow the Python launcher to automatically fetch the correct binary for the user’s platform, including Android.</p><p>Until then, the local Go build described above is the correct and supported approach for Termux users.</p></body></html>