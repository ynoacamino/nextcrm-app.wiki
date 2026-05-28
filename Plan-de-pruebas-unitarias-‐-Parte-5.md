<html>
<body>
<!--StartFragment--><div class="qMYqUG_convSearchResultHighlightRoot"><div class="" data-turn-id-container="request-WEB:e5d156e1-10b6-4c55-bbd7-7657e9ef9813-0" data-is-intersecting="true"><section class="text-token-text-primary w-full focus:outline-none has-data-writing-block:pointer-events-none [&amp;:has([data-writing-block])&gt;*]:pointer-events-auto R6Vx5W_threadScrollVars scroll-mb-[calc(var(--scroll-root-safe-area-inset-bottom,0px)+var(--thread-response-height))] scroll-mt-[calc(var(--header-height)+min(200px,max(70px,20svh)))]" dir="auto" data-turn-id="request-WEB:e5d156e1-10b6-4c55-bbd7-7657e9ef9813-0" data-turn-id-container="request-WEB:e5d156e1-10b6-4c55-bbd7-7657e9ef9813-0" data-testid="conversation-turn-2" data-scroll-anchor="false" data-turn="assistant"><div class="text-base my-auto mx-auto pb-10 [--thread-content-margin:var(--thread-content-margin-xs,calc(var(--spacing)*4))] @w-sm/main:[--thread-content-margin:var(--thread-content-margin-sm,calc(var(--spacing)*6))] @w-lg/main:[--thread-content-margin:var(--thread-content-margin-lg,calc(var(--spacing)*16))] px-(--thread-content-margin)"><div class="[--thread-content-max-width:40rem] @w-lg/main:[--thread-content-max-width:48rem] mx-auto max-w-(--thread-content-max-width) flex-1 group/turn-messages focus-visible:outline-hidden relative flex w-full min-w-0 flex-col agent-turn"><div class="flex max-w-full flex-col gap-4 grow"><div data-message-author-role="assistant" data-message-id="82df7449-dcfe-48f4-b754-f95103e71a9d" data-turn-start-message="true" dir="auto" tabindex="0" data-message-model-slug="gpt-5-5-thinking" class="min-h-8 text-message relative flex w-full flex-col items-end gap-2 text-start break-words whitespace-normal outline-none keyboard-focused:focus-ring [.text-message+&amp;]:mt-1"><div class="flex w-full flex-col gap-1 empty:hidden"><div class="markdown prose dark:prose-invert wrap-break-word w-full dark markdown-new-styling"><h1 data-section-id="12db6ur" data-start="477" data-end="528">Plan de Pruebas Unitarias — i18n y Server Actions</h1>
<h2 data-section-id="xg6ycx" data-start="530" data-end="548">1. Introducción</h2>
<p data-start="550" data-end="654">Este plan detalla las pruebas unitarias enfocadas únicamente en dos funcionalidades críticas de NextCRM:</p>
<ol data-start="656" data-end="893">
<li data-section-id="m5kxg4" data-start="656" data-end="758">
<strong data-start="659" data-end="667">i18n</strong> — configuración de locales, carga de mensajes, fallback de idioma y navegación localizada.
</li>
<li data-section-id="1ms4fh7" data-start="759" data-end="893">
<strong data-start="762" data-end="780">Server Actions</strong> — validación con Zod, autenticación/autorización, persistencia, manejo de errores y serialización de respuestas.
</li>
</ol>
<p data-start="895" data-end="1064">El repositorio contiene carpetas dedicadas a <code data-start="940" data-end="946">i18n</code>, <code data-start="948" data-end="957">locales</code> y <code data-start="960" data-end="969">actions</code>, además de configuración de Jest para pruebas unitarias. <span class="" data-state="closed"></span></p>
<hr data-start="1066" data-end="1069">
<h2 data-section-id="iacqmh" data-start="1071" data-end="1093">2. Objetivo general</h2>
<p data-start="1095" data-end="1133">Validar el correcto funcionamiento de:</p>
<ul data-start="1135" data-end="1533">
<li data-section-id="1gvypu" data-start="1135" data-end="1201">
Resolución de locale soportado y fallback al locale por defecto.
</li>
<li data-section-id="xgnvf9" data-start="1202" data-end="1265">
Carga correcta de mensajes desde archivos JSON de traducción.
</li>
<li data-section-id="2emjp2" data-start="1266" data-end="1330">
Uso de navegación localizada mediante wrappers de <code data-start="1318" data-end="1329">next-intl</code>.
</li>
<li data-section-id="yi10l" data-start="1331" data-end="1413">
Ejecución segura de Server Actions con validación, permisos y manejo de errores.
</li>
<li data-section-id="1suhhsg" data-start="1414" data-end="1461">
Persistencia correcta usando Prisma mockeado.
</li>
<li data-section-id="oo7x5w" data-start="1462" data-end="1533">
Respuestas serializadas para datos con <code data-start="1503" data-end="1512">Decimal</code> u objetos complejos.
</li>
</ul>
<hr data-start="1535" data-end="1538">
<h2 data-section-id="15c95x8" data-start="1540" data-end="1564">3. Alcance de pruebas</h2>
<h3 data-section-id="v6e55l" data-start="1566" data-end="1578">Incluido</h3>
<ul data-start="1580" data-end="1951">
<li data-section-id="1d54ah4" data-start="1580" data-end="1617">
Configuración de <code data-start="1599" data-end="1616">i18n/routing.ts</code>.
</li>
<li data-section-id="62u8md" data-start="1618" data-end="1655">
Configuración de <code data-start="1637" data-end="1654">i18n/request.ts</code>.
</li>
<li data-section-id="ccp6pv" data-start="1656" data-end="1705">
Wrappers de navegación en <code data-start="1684" data-end="1704">i18n/navigation.ts</code>.
</li>
<li data-section-id="ur1j7p" data-start="1706" data-end="1753">
Middleware/proxy relacionado con <code data-start="1741" data-end="1752">next-intl</code>.
</li>
<li data-section-id="1fv3s7d" data-start="1754" data-end="1834">
Server Actions en <code data-start="1774" data-end="1784">actions/</code>, especialmente acciones tipo <code data-start="1814" data-end="1822">create</code> y <code data-start="1825" data-end="1833">update</code>.
</li>
<li data-section-id="1gtg8ev" data-start="1835" data-end="1864">
Validación con schemas Zod.
</li>
<li data-section-id="1u3gtt0" data-start="1865" data-end="1896">
Autenticación y autorización.
</li>
<li data-section-id="1h6ymzb" data-start="1897" data-end="1920">
Transacciones Prisma.
</li>
<li data-section-id="5q4j0z" data-start="1921" data-end="1951">
Serialización de respuestas.
</li>
</ul>
<h3 data-section-id="1t4uhkz" data-start="1953" data-end="1965">Excluido</h3>
<ul data-start="1967" data-end="2154">
<li data-section-id="tbfgie" data-start="1967" data-end="1981">
Pruebas E2E.
</li>
<li data-section-id="1sskvf2" data-start="1982" data-end="1994">
UI visual.
</li>
<li data-section-id="1ybcj9p" data-start="1995" data-end="2105">
Módulos de invoices como numeración, divisas o lifecycle, salvo cuando sirvan como ejemplo de Server Action.
</li>
<li data-section-id="1vt42lw" data-start="2106" data-end="2119">
API routes.
</li>
<li data-section-id="1kmiri6" data-start="2120" data-end="2134">
Performance.
</li>
<li data-section-id="1d5tgug" data-start="2135" data-end="2154">
Pruebas manuales.
</li>
</ul>
<hr data-start="2156" data-end="2159">
<h2 data-section-id="17cvjfr" data-start="2161" data-end="2191">4. Funcionalidades a probar</h2>
<h2 data-section-id="rj3r4w" data-start="2193" data-end="2204">4.1 i18n</h2>
<h3 data-section-id="k1ryhl" data-start="2206" data-end="2230">Archivos principales</h3>
<ul data-start="2232" data-end="2326">
<li data-section-id="1qxrnz0" data-start="2232" data-end="2251">
<code data-start="2234" data-end="2251">i18n/routing.ts</code>
</li>
<li data-section-id="13ggs41" data-start="2252" data-end="2271">
<code data-start="2254" data-end="2271">i18n/request.ts</code>
</li>
<li data-section-id="14h6y7e" data-start="2272" data-end="2294">
<code data-start="2274" data-end="2294">i18n/navigation.ts</code>
</li>
<li data-section-id="1joezyl" data-start="2295" data-end="2307">
<code data-start="2297" data-end="2307">proxy.ts</code>
</li>
<li data-section-id="15l52f4" data-start="2308" data-end="2326">
<code data-start="2310" data-end="2326">locales/*.json</code>
</li>
</ul>
<p data-start="2328" data-end="2797">La configuración de routing soporta los locales <code data-start="2376" data-end="2380">en</code>, <code data-start="2382" data-end="2386">cz</code>, <code data-start="2388" data-end="2392">de</code> y <code data-start="2395" data-end="2399">uk</code>, con <code data-start="2405" data-end="2409">en</code> como locale por defecto. <br data-start="2472" data-end="2475">
La configuración de request valida el locale solicitado, usa fallback al default y carga mensajes desde <code data-start="2579" data-end="2606">../locales/${locale}.json</code>. <br data-start="2645" data-end="2648">
La navegación exporta wrappers localizados como <code data-start="2696" data-end="2702">Link</code>, <code data-start="2704" data-end="2714">redirect</code>, <code data-start="2716" data-end="2729">usePathname</code>, <code data-start="2731" data-end="2742">useRouter</code> y <code data-start="2745" data-end="2758">getPathname</code>. </p>
<h3 data-section-id="1dhyhu2" data-start="2799" data-end="2836">Funciones / comportamientos clave</h3>
<ul data-start="2838" data-end="3042">
<li data-section-id="8afu01" data-start="2838" data-end="2857">
<code data-start="2840" data-end="2857">routing.locales</code>
</li>
<li data-section-id="133n1ll" data-start="2858" data-end="2883">
<code data-start="2860" data-end="2883">routing.defaultLocale</code>
</li>
<li data-section-id="1yln31m" data-start="2884" data-end="2909">
<code data-start="2886" data-end="2909">getRequestConfig(...)</code>
</li>
<li data-section-id="9dcsqd" data-start="2910" data-end="2928">
<code data-start="2912" data-end="2928">hasLocale(...)</code>
</li>
<li data-section-id="19ah920" data-start="2929" data-end="2959">
Import dinámico de mensajes.
</li>
<li data-section-id="1r1ebnf" data-start="2960" data-end="2989">
<code data-start="2962" data-end="2989">createNavigation(routing)</code>
</li>
<li data-section-id="17ik4q2" data-start="2990" data-end="3042">
Delegación del proxy hacia <code data-start="3019" data-end="3041">next-intl/middleware</code>.
</li>
</ul>
<h3 data-section-id="1qh91cr" data-start="3044" data-end="3063">Casos de prueba</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
ID | Función / módulo | Escenario | Entrada | Resultado esperado | Prioridad
-- | -- | -- | -- | -- | --
CP-I18N-001 | routing | Locales soportados definidos correctamente | Config actual | ["en", "cz", "de", "uk"] | Alta
CP-I18N-002 | routing | Locale por defecto | Config actual | defaultLocale = "en" | Alta
CP-I18N-003 | request | Locale válido en | requestLocale = "en" | Retorna locale: "en" y carga locales/en.json | Alta
CP-I18N-004 | request | Locale válido cz | requestLocale = "cz" | Retorna locale: "cz" y carga locales/cz.json | Alta
CP-I18N-005 | request | Locale válido de | requestLocale = "de" | Retorna locale: "de" y carga locales/de.json | Media
CP-I18N-006 | request | Locale válido uk | requestLocale = "uk" | Retorna locale: "uk" y carga locales/uk.json | Media
CP-I18N-007 | request | Locale no soportado | requestLocale = "es" | Usa fallback locale: "en" | Alta
CP-I18N-008 | request | Locale undefined/null | requestLocale = undefined | Usa fallback locale: "en" | Alta
CP-I18N-009 | request | Carga de mensajes | Locale existente | messages contiene objeto JSON válido | Alta
CP-I18N-010 | request | Timezone configurado | Cualquier locale válido | timeZone = "Europe/Prague" | Media
CP-I18N-011 | navigation | Wrappers exportados | Import de i18n/navigation.ts | Exporta Link, redirect, usePathname, useRouter, getPathname | Alta
CP-I18N-012 | navigation | Usa routing centralizado | Mock de createNavigation | Se llama con routing | Alta
CP-I18N-013 | proxy | Ruta no API con sesión | Path normal + cookie válida | Delega a intlMiddleware(req) | Alta
CP-I18N-014 | proxy | Ruta no API sin sesión | /dashboard, sin cookie | Redirige a /sign-in | Alta
CP-I18N-015 | proxy | Página auth sin sesión | /sign-in, sin cookie | No redirige en bucle; delega a i18n | Alta
CP-I18N-016 | proxy | Ruta API auth | /api/auth/* | Retorna NextResponse.next() sin pasar por i18n | Alta
CP-I18N-017 | proxy | Ruta API admin sin sesión | /api/admin/* | Retorna JSON 401 { error: "Unauthenticated" } | Alta
CP-I18N-018 | proxy | Ruta Inngest | /api/inngest/* | Retorna NextResponse.next() | Media
CP-I18N-019 | locales | Llaves críticas existen en todos los locales | en/cz/de/uk.json | No faltan keys obligatorias | Alta
CP-I18N-020 | locales | No hay traducciones vacías | JSON de cada locale | No existen valores "", null o undefined en keys críticas | Media

</div></div>
<hr data-start="16494" data-end="16497">
<h2 data-section-id="pv471k" data-start="16499" data-end="16533">14. Resultado esperado del plan</h2>
<p data-start="16535" data-end="16600">Al finalizar, debe existir una suite de pruebas que confirme que:</p>
<ul data-start="16602" data-end="17194">
<li data-section-id="q0gs4g" data-start="16602" data-end="16651">
Los locales soportados funcionan correctamente.
</li>
<li data-section-id="1fkqrhf" data-start="16652" data-end="16712">
El fallback a <code data-start="16668" data-end="16672">en</code> funciona cuando el locale no es válido.
</li>
<li data-section-id="enf6nf" data-start="16713" data-end="16761">
Los mensajes se cargan desde <code data-start="16744" data-end="16760">locales/*.json</code>.
</li>
<li data-section-id="14sj51v" data-start="16762" data-end="16829">
La navegación localizada usa la configuración central de routing.
</li>
<li data-section-id="1imnnce" data-start="16830" data-end="16892">
El proxy respeta auth, rutas API y delegación a <code data-start="16880" data-end="16891">next-intl</code>.
</li>
<li data-section-id="14m8b03" data-start="16893" data-end="16938">
Las Server Actions validan entrada con Zod.
</li>
<li data-section-id="1h69ba0" data-start="16939" data-end="17011">
Las Server Actions manejan correctamente autenticación y autorización.
</li>
<li data-section-id="13gfbyu" data-start="17012" data-end="17082">
Las acciones <code data-start="17027" data-end="17035">create</code> y <code data-start="17038" data-end="17046">update</code> escriben datos esperados en Prisma.
</li>
<li data-section-id="1sipfu4" data-start="17083" data-end="17134">
Las respuestas se serializan antes de devolverse.
</li>
<li data-section-id="uswvip" data-start="17135" data-end="17194">
No se prueba nada fuera de <strong data-start="17164" data-end="17172">i18n</strong> y <strong data-start="17175" data-end="17193">Server Actions</strong>.
</li>
</ul>
</div></div></div></div><div class="z-0 flex min-h-[46px] justify-start"></div><div class="mt-3 w-full empty:hidden"><div class="text-center"></div></div></div></div></section></div></div><div aria-hidden="true" class="pointer-events-none -mt-px h-px translate-y-[calc(var(--scroll-root-safe-area-inset-bottom)-14*var(--spacing))]"></div><!--EndFragment-->
</body>
</html>