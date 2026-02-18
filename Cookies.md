Some components (e.g. the youtube based video embeds) are dependent on the user accepting cookies in order for them to be loaded. While this is desirable, and should fail into a block on production, it can be annoying in development where the cookie checker doesn't work and we don't have access to a full, localhost friendly copy of Civic.

To bypass the cookie checker in that component, add the following to the window object (probably in app.vue):

`window.bypassCookiesLoaded = true`

`window.bypassCookiesRequired = true`

or set them to true in the console to temporarily remove the blocks for one page view. Note that the latter will also work in prod which can be occasionally useful to debug something.

Caveat emptor - those lines cannot be committed into the release codebase.