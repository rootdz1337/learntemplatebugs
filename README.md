# learntemplatebugs
all template based injection

1. SSTI via `render_template_string` in Flask error handlers
2. Client-side template injection in Vue `v-html` with user-controlled slot content
3. Server-side template injection in Jinja2 `{% include %}` path traversal
4. Template injection through Twig `|map` filter with dynamic callbacks
5. SSTI in Handlebars `compile()` on user-supplied partials
6. Template injection via Mustache lambda sections in email templates
7. Expression injection in Thymeleaf `__${...}__` preprocessing
8. SSTI in Pug `compileClient()` with untrusted mixin names
9. Template injection through ERB `binding` objects in Rails mailers
10. SSTI in Nunjucks `renderString` with async filter injection

**template-related bugs** (not injection) 

1. **Off-by-one in template loop bounds causes silent truncation of last item**
2. **Template cache key collision leaks one tenant's rendered output to another**
3. **Whitespace-control tag strips significant newlines in CSV export templates**
4. **Nested template inheritance drops block overrides after 3 levels deep**
5. **Locale-aware number formatting in templates breaks on RTL locales**
6. **Template partial resolution picks wrong file when names differ only by case**
7. **Async template rendering race condition returns stale cached fragment**
8. **Template inheritance cycle causes stack overflow instead of graceful error**
9. **Auto-escaping disabled after `include` in certain template engines**
10. **Template reload watcher misses changes to included partials, serving stale output**

**template language** bugs.
 
1. **Jinja2 `{% set %}` inside `{% block %}` leaks scope to sibling blocks**
2. **Twig `|default` filter evaluates argument eagerly, triggering side effects**
3. **Handlebars `{{#each}}` mutates parent context via `@root` assignment**
4. **Mustache dotted-name lookup fails silently on falsy intermediate values**
5. **Liquid `{% assign %}` inside `{% capture %}` not visible after capture ends**
6. **Nunjucks `{% include %}` ignores `ignore missing` when path has trailing slash**
7. **Pug mixin `block` content lost when mixin is called recursively**
8. **EJS `<%= %>` inside `<%- include() %>` double-escapes HTML entities**
9. **Thymeleaf `th:with` variable shadowing breaks `th:each` iteration status**
10. **ERB `<%= yield %>` inside `content_for` drops layout-local variables**

**template-oriented languages** (languages whose core paradigm is templating, not web frameworks).

1. **String interpolation in template literals fails on nested `${}` with escaped backticks**
2. **Macro hygiene violation lets template-local bindings shadow caller variables**
3. **Whitespace-trimming operator eats significant indentation in nested blocks**
4. **Recursive template expansion hits depth limit without clear cycle diagnostic**
5. **Quasiquote unquote-splicing drops trailing element on empty list**
6. **Partial application of template parameters binds arguments in wrong order**
7. **Compile-time template evaluation diverges from runtime evaluation on NaN**
8. **Heredoc-style template delimiters collide with embedded closing sequences**
9. **Lazy template fragments capture mutable environment by reference, not value**
10. **Cross-module template import loses default parameter values**

# NEW RESEARCH 

1. SSTI in template literal tag functions via untrusted interpolation values
2. Code injection through macro expansion with user-controlled arguments
3. Quasiquote unquote injection in staged templates
4. Compile-time template evaluation executes attacker expressions
5. Partial application injection at template bind time
6. Heredoc delimiter injection breaks template context
7. Recursive template expansion injection via self-referential payloads
8. Cross-module template import injection through default parameters
9. Lazy fragment injection runs untrusted environment code
10. Whitespace-trimming operator injection bypasses sandbox
11. Jinja2 `{% include %}` path traversal to SSTI
12. Twig `|map` callback injection via dynamic filter names
13. Handlebars `compile()` on user-supplied partials
14. Mustache lambda section injection in email templates
15. Thymeleaf `__${...}__` preprocessing expression injection
16. Pug `compileClient()` mixin name injection
17. ERB `binding` object injection in mailers
18. Nunjucks `renderString` async filter injection
19. Liquid `{% render %}` parameter injection into partial scope
20. EJS `<%- include() %>` path injection
21. Velocity `#evaluate()` directive injection
22. Freemarker `?new()` built-in instantiation injection
23. Smarty `{php}` tag injection in legacy configs
24. Blade `@php` directive injection via compiled cache poisoning
25. Razor `@Html.Raw()` with template-injected expressions
26. Go `text/template` method call injection via exported fields
27. Go `html/template` `template.HTML` bypass via typed nil
28. Rust Tera `get_env` function injection
29. Rust Askama compile-time injection via build script inputs
30. Scala Twirl template parameter injection
31. Kotlin Freemarker `?interpret` injection
32. Ruby Slim `==` interpolation injection
33. Ruby Haml `:ruby` filter injection
34. PHP Twig `_self` import injection
35. PHP Blade `@include` dynamic path injection
36. Python Mako `<% %>` block injection via namespace
37. Python Chameleon `tal:content` expression injection
38. Python Genshi `py:match` injection
39. Node Lodash `_.template` variable option injection
40. Node doT `{{= }}` evaluation injection
41. Node Eta `include` path injection
42. Node Squirrelly `helpers` injection via template data
43. Java Pebble `include` dynamic path injection
44. Java JSP EL injection via `${}` in tag attributes
45. Java Thymeleaf `th:insert` fragment expression injection
46. Java FreeMarker `?interpret` user template injection
47. .NET Razor `@inject` service injection via view component
48. .NET Scriban `import` directive injection
49. .NET Fluid `render` filter injection
50. Perl Template Toolkit `PROCESS` dynamic path injection
51. Lua Cosmo `$var` interpolation injection
52. Elixir EEx `<%= %>` injection via assigns
53. Erlang ErlyDTL `include` path injection
54. Clojure Selmer `include` tag injection
55. Haskell Shakespeare `$()` interpolation injection
56. OCaml Tyxml `ppx` injection via quoted templates
57. Dart Mustache `{{#lambda}}` injection
58. Swift Stencil `include` path injection
59. C++ inja `include` path injection
60. Crystal Kilt `render` injection
61. Julia Mustache `{{{ }}}` unescaped injection
62. R whisker `{{{ }}}` injection
63. MATLAB template engine `eval` injection
64. Salesforce Visualforce `{!$CurrentPage}` injection
65. Shopify Liquid `{% include %}` path injection
66. Hugo Go template `partial` path injection
67. Jekyll Liquid `{% include_relative %}` injection
68. Eleventy Nunjucks `include` path injection
69. Astro `set:html` directive injection
70. Svelte `{@html}` expression injection
71. Vue `v-html` with template-compiled content
72. Angular `[innerHTML]` sanitizer bypass via template
73. React `dangerouslySetInnerHTML` with template output
74. Solid `innerHTML` directive injection
75. Qwik `dangerouslySetInnerHTML` hydration injection
76. Marko `<include>` dynamic path injection
77. Lit `unsafeHTML` directive injection
78. Polymer `dom-bind` template injection
79. Alpine `x-html` expression injection
80. HTMX `hx-get` template URL injection
81. Jinja2 `{% import %}` path traversal to SSTI
82. Twig `source()` function arbitrary file read to SSTI
83. Handlebars `lookup` helper prototype chain injection
84. Mustache partial name injection via dynamic registration
85. Liquid `{% assign %}` + `{% render %}` scope leak injection
86. Nunjucks `constructor` property access sandbox escape
87. Pug `include` with `filter` option injection
88. EJS `settings['view options']` injection
89. Velocity `$class.inspect()` sandbox escape
90. Freemarker `?api` built-in sandbox escape
91. Smarty `{math}` function injection
92. Blade `@component` class injection
93. Razor `@model` type confusion injection
94. Go `text/template` `call` builtin arbitrary function injection
95. Tera `__tera_context` leakage to SSTI
96. Mako `self.module` namespace injection
97. Chameleon `metal:define-macro` injection
98. Lodash `_.template` `imports` option injection
99. Eta `useData` prototype pollution to SSTI
100. Pebble `getAttribute` reflection injection to RCE

# NEW BUGS 

**novel template injection attack titles**

1. Polyglot template payloads that survive multiple engine parse passes
2. Template injection via Unicode normalization mismatch between parser and evaluator
3. SSTI through template inheritance graph poisoning across shared partials
4. Injection via template cache key collision to serve attacker-compiled template
5. Delimiter confusion attack using overlapping open/close sequences
6. Template injection through locale-specific date format strings
7. SSTI via template reload watcher race condition
8. Injection through template precompilation manifest tampering
9. Template injection via source map comments embedded in partials
10. SSTI through template minifier whitespace collapsing
11. Injection via template bundler chunk boundary splitting
12. SSTI through template hot-reload websocket message forgery
13. Injection via template partial name case-folding on case-insensitive FS
14. Template injection through symlinked partial resolution
15. SSTI via template path traversal in `include` with URL-encoded separators
16. Injection through template parameter pollution across nested includes
17. SSTI via template macro name collision with builtins
18. Injection through template filter chain reassignment
19. SSTI via template context inheritance from parent request
20. Injection through template fragment caching key omission
21. SSTI via template sandbox escape through prototype chain walking
22. Injection through template autoescape toggle via attribute injection
23. SSTI via template safe-string type confusion
24. Injection through template raw-block delimiter smuggling
25. SSTI via template comment syntax differential parsing
26. Injection through template whitespace-control tag abuse
27. SSTI via template expression language type coercion gadgets
28. Injection through template loop variable shadowing of globals
29. SSTI via template `with`-scope leakage into included partial
30. Injection through template default-filter side-effect chaining
31. SSTI via template ternary operator short-circuit side effects
32. Injection through template string concatenation operator overloading
33. SSTI via template arithmetic operator dispatch to attacker objects
34. Injection through template comparison operator `__eq__` gadget
35. SSTI via template iteration protocol `__iter__` gadget
36. Injection through template attribute access `__getattr__` gadget
37. SSTI via template subscript `__getitem__` gadget
38. Injection through template call `__call__` gadget
39. SSTI via template format-string `__format__` gadget
40. Injection through template string conversion `__str__` gadget
41. SSTI via template hash `__hash__` gadget in cache keys
42. Injection through template pickling of cached compiled templates
43. SSTI via template serializer deserialization of context
44. Injection through template session-stored compiled fragments
45. SSTI via template cookie-stored partial names
46. Injection through template header-injected fragment selectors
47. SSTI via template query-param-driven block overrides
48. Injection through template fragment identifier URL parsing
49. SSTI via template streaming response chunk injection
50. Injection through template async generator yield injection
51. SSTI via template coroutine await injection
52. Injection through template promise resolution context leak
53. SSTI via template observable subscription injection
54. Injection through template reactive dependency tracking abuse
55. SSTI via template computed property getter injection
56. Injection through template watcher callback injection
57. SSTI via template slot content projection injection
58. Injection through template scoped-slot prop injection
59. SSTI via template render-prop injection
60. Injection through template higher-order component injection
61. SSTI via template directive argument injection
62. Injection through template modifier expression injection
63. SSTI via template event handler expression injection
64. Injection through template binding expression injection
65. SSTI via template two-way binding setter injection
66. Injection through template ref callback injection
67. SSTI via template teleport target injection
68. Injection through template portal container injection
69. SSTI via template suspense fallback injection
70. Injection through template error boundary fallback injection
71. SSTI via template hydration mismatch payload
72. Injection through template SSR-to-CSR state transfer
73. SSTI via template island architecture prop injection
74. Injection through template partial hydration boundary injection
75. SSTI via template streaming SSR chunk injection
76. Injection through template edge-runtime eval injection
77. SSTI via template CDN edge include injection
78. Injection through template build-time macro expansion injection
79. SSTI via template compile-time constant folding injection
80. Injection through template dead-code elimination side effects
81. SSTI via template tree-shaking reachability confusion
82. Injection through template module federation remote injection
83. SSTI via template dynamic import injection
84. Injection through template import-map override injection
85. SSTI via template WASM component injection
86. Injection through template sandbox iframe srcdoc injection
87. SSTI via template shadow DOM slot injection
88. Injection through template declarative shadow DOM injection
89. SSTI via template custom element definition injection
90. Injection through template attribute-change callback injection
91. SSTI via template mutation observer injection
92. Injection through template intersection observer injection
93. SSTI via template resize observer injection
94. Injection through template postMessage origin confusion
95. SSTI via template cross-origin iframe template reuse
96. Injection through template service worker cached template poisoning
97. SSTI via template shared-worker context leakage
98. Injection through template broadcast channel message injection
99. SSTI via template IndexedDB-stored compiled template injection
100. Injection through template Cache API response template substitution

