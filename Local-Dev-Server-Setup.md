Might want to install [Node Version Manager](https://github.com/nvm-sh/nvm) and run `nvm use v8` to travel back in time to a point when the dev server worked perfectly.

Setup:
```
npm install
```

# Local Modifications

Modify Extensions/xkit_patches.js and xkit.js as follows:

```diff
diff --git a/Extensions/xkit_patches.js b/Extensions/xkit_patches.js
index 915c8a0a..725c021f 100644
--- a/Extensions/xkit_patches.js
+++ b/Extensions/xkit_patches.js
@@ -3287,7 +3287,7 @@ XKit.extensions.xkit_patches = new Object({
                },
                "7.8.1": function() {
                        XKit.download.github_fetch = function(path, callback) {
-                               var url = 'https://new-xkit.github.io/XKit/Extensions/dist/' + path;
+                               var url = 'https://localhost:31337/Extensions/dist/' + path;
                                GM_xmlhttpRequest({
                                        method: "GET",
                                        url: url,
diff --git a/manifest.json b/manifest.json
index 9e964097..0b8026ad 100644
--- a/manifest.json
+++ b/manifest.json
@@ -31,7 +31,7 @@
   "minimum_chrome_version": "44.0",
   "name": "New XKit",
   "author": "New XKit Team",
-  "permissions": ["storage", "unlimitedStorage", "*://*.tumblr.com/*", "https://new-xkit.github.io/XKit/*", "https://cloud.new-xkit.com/*" ],
+  "permissions": ["storage", "unlimitedStorage", "*://*.tumblr.com/*", "https://new-xkit.github.io/XKit/*", "https://cloud.new-xkit.com/*", "*://localhost:31337/*" ],
   "version": "7.9.2",
   "web_accessible_resources": [ "manifest.json", "editor.js" ],
   "applications": {
diff --git a/xkit.js b/xkit.js
index f3b3039f..3cb1b5fe 100755
--- a/xkit.js
+++ b/xkit.js
@@ -192,7 +192,7 @@ var xkit_global_start = Date.now();  // log start timestamp
                download: {
                        // TODO: implement as module, lose most of this code
                        github_fetch: function(path, callback) {
-                               var url = 'https://new-xkit.github.io/XKit/Extensions/dist/' + path;
+                               var url = 'https://localhost:31337/Extensions/dist/' + path;
                                GM_xmlhttpRequest({
                                        method: "GET",
                                        url: url,
(END)
```

Run gulp build:webext to bundle the extension and load this into Firefox or Chrome.

# Running the server

Next, start the local dev server to talk to your local extension install and pick up code changes automatically.

```
gulp server
```
