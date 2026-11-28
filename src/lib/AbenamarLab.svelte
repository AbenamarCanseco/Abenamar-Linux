<script>
 import { onMount } from 'svelte';
 let open=false, tab='inicio', name='hola.py', code='print("Hola desde Abenamar-Linux")\n', status='', files={}, done={}, ready=false;
 const lessons=[
 {id:'l1',area:'Linux',title:'Explorar archivos',cmd:'pwd; ls -la; cat /etc/os-release',desc:'Identifica tu directorio, archivos y distribución.'},
 {id:'l2',area:'Linux',title:'Crear un proyecto',cmd:'mkdir -p ~/laboratorio; cd ~/laboratorio; touch notas.txt; ls',desc:'Crea una carpeta y un archivo.'},
 {id:'l3',area:'Linux',title:'Permisos y procesos',cmd:'id; ls -l; ps aux',desc:'Inspecciona usuarios, permisos y procesos.'},
 {id:'l4',area:'Linux',title:'Recursos',cmd:'df -h; free -m',desc:'Consulta el almacenamiento y memoria reportados por el entorno.'},
 {id:'p1',area:'Python',title:'Primer programa',cmd:'python3 -c "print(2 + 3)"',desc:'Ejecuta Python y verifica que imprime 5.'},
 {id:'p2',area:'Python',title:'Automatización',cmd:'python3 -c "print(sum(range(1,101)))"',desc:'Calcula la suma del 1 al 100.'},
 {id:'p3',area:'Python',title:'Archivos',cmd:'python3 -c "from pathlib import Path; Path(\'datos.txt\').write_text(\'sensor=25\\n\')" ; cat datos.txt',desc:'Genera un registro de un sensor simulado.'},
 {id:'c1',area:'C',title:'Compilar C',cmd:'gcc --version; gcc -o /tmp/hola examples/c/helloworld.c && /tmp/hola',desc:'Compila el ejemplo incluido desde tu carpeta personal.'},
 {id:'c2',area:'C++',title:'Compilador C++',cmd:'g++ --version',desc:'Comprueba disponibilidad; si falta, deberá instalarse en una futura imagen.'},
 {id:'d1',area:'DevOps',title:'Git y Node.js',cmd:'git --version; node --version',desc:'Comprueba tus herramientas de desarrollo.'},
 {id:'d2',area:'DevOps',title:'Red y DNS',cmd:'curl --max-time 10 -I https://developers.cloudflare.com',desc:'Requiere conectividad mediante Tailscale y un nodo de salida.'}
 ];
 const templates={ 'hola.py':'print("Hola desde Abenamar-Linux")\n','hola.c':'#include <stdio.h>\nint main(void) { puts("Hola Linux"); return 0; }\n','hola.cpp':'#include <iostream>\nint main() { std::cout << "Hola Linux\\n"; }\n','script.sh':'#!/bin/bash\necho "Hola Linux"\n' };
 onMount(()=>{try{const s=JSON.parse(localStorage.getItem('abenamar-lab-v2')||'{}');files=s.files||{};done=s.done||{};name=s.name||name;code=typeof s.code==='string'?s.code:code;}catch(e){status='No se pudo recuperar el almacenamiento local.';}ready=true;});
 $: if(ready){try{localStorage.setItem('abenamar-lab-v2',JSON.stringify({files,done,name,code}));}catch(e){status='No hay espacio o permiso para guardar localmente.';}}
 $: completed=lessons.filter(l=>done[l.id]).length;
 function valid(){return /^[A-Za-z0-9][A-Za-z0-9._-]{0,79}$/.test(name);}
 function save(){if(!valid()){status='Usa un nombre de archivo simple, sin rutas.';return;}files={...files,[name]:code};status='Archivo guardado en el navegador.';}
 function load(n){name=n;code=files[n];tab='editor';status='Archivo abierto.';}
 function remove(n){if(!confirm('¿Eliminar '+n+' del laboratorio local?'))return;const f={...files};delete f[n];files=f;}
 function selectTemplate(n){name=n;code=templates[n];status='Plantilla cargada.';}
 async function copy(value){try{await navigator.clipboard.writeText(value);status='Copiado. Pégalo manualmente en la terminal cuando aparezca el prompt.';}catch(e){status='No se pudo copiar. Selecciona y copia el texto manualmente.';}}
 function download(){if(!valid()){status='Nombre de archivo inválido.';return;}const u=URL.createObjectURL(new Blob([code],{type:'text/plain'}));const a=document.createElement('a');a.href=u;a.download=name;a.click();setTimeout(()=>URL.revokeObjectURL(u),1000);}
 async function importFile(e){const f=e.currentTarget.files?.[0];if(!f)return;if(f.size>500000){status='Archivo demasiado grande (máximo 500 KB).';return;}name=f.name;code=await f.text();tab='editor';status='Archivo importado. Guarda para conservarlo localmente.';}
 function shellCommand(){if(!valid()){status='Nombre de archivo inválido.';return;}let marker='ABENAMAR_EOF';while(code.split(/\r?\n/).includes(marker))marker+='_X';copy("cat > "+name+" <<'"+marker+"'\n"+code+(code.endsWith('\n')?'':'\n')+marker+"\n");}
 function toggle(id){done={...done,[id]:!done[id]};}
</script>

<button class="launcher" on:click={()=>open=!open} aria-expanded={open} aria-label="Abrir laboratorio">AL / LAB 2.0</button>
{#if open}
<section class="lab" aria-label="Laboratorio Abenamar Linux">
 <header><div class="brand"><svg viewBox="0 0 48 48" aria-hidden="true"><rect width="48" height="48" rx="12" fill="#f38020"/><path d="M11 32 20 15h7l10 17h-7l-2-4H19l-2 4zm10-9h5l-2.5-5z" fill="#111827"/><path d="M10 37h28" stroke="#111827" stroke-width="2"/></svg><div><strong>Abenamar-Linux</strong><small>LABORATORIO PERSONAL / V2.0</small></div></div><button on:click={()=>open=false} aria-label="Cerrar laboratorio">Cerrar ×</button></header>
 <nav aria-label="Secciones">{#each [['inicio','Inicio'],['editor','Editor'],['archivos','Archivos'],['cursos','Cursos'],['cloud','Cloudflare']] as item}<button class:active={tab===item[0]} on:click={()=>{tab=item[0];status='';}}>{item[1]}</button>{/each}</nav>
 <div class="body">
 {#if tab==='inicio'}
 <p class="eyebrow">DEBIAN 12 · WEBVM</p><h1>Tu espacio de ingeniería.</h1><p>Practica Linux, programa y organiza tus proyectos sin contratar un servidor. La terminal original permanece abierta detrás de este panel.</p>
 <div class="progress"><strong>{completed} / {lessons.length} prácticas</strong><progress value={completed} max={lessons.length}></progress></div>
 <div class="tiles"><button on:click={()=>open=false}>Terminal real de WebVM <small>Volver al entorno Debian</small></button><button on:click={()=>tab='editor'}>Editor de código <small>Python, C, C++ y Bash</small></button><button on:click={()=>tab='cursos'}>Aprender Linux <small>Ejercicios paso a paso</small></button><button on:click={()=>tab='archivos'}>Mis archivos <small>Almacenamiento local</small></button></div>
 <p class="note">WebVM utiliza los recursos de tu dispositivo. Los archivos del editor son independientes del disco virtual. Respalda tu trabajo.</p>
 {:else if tab==='editor'}
 <h1>Editor de código</h1><p>Edita, guarda o descarga tu programa. Para llevarlo al disco Linux, copia el comando y pégalo en Bash.</p>
 <div class="tools">{#each Object.keys(templates) as n}<button on:click={()=>selectTemplate(n)}>{n}</button>{/each}</div>
 <label>Nombre de archivo <input bind:value={name} /></label><textarea aria-label="Código fuente" bind:value={code} spellcheck="false"></textarea>
 <div class="tools"><button on:click={save}>Guardar</button><button on:click={download}>Descargar</button><button on:click={()=>copy(code)}>Copiar código</button><button on:click={shellCommand}>Copiar comando para Linux</button></div>
 <p class="note">Ejecuta python3 archivo.py o gcc archivo.c -o programa desde la terminal después de crear el archivo. No pegues comandos mientras otro programa esté ejecutándose.</p>
 {:else if tab==='archivos'}
 <h1>Archivos del laboratorio</h1><p>Archivos de texto guardados en este navegador, no en el disco Debian.</p><label class="import">Importar archivo de texto <input type="file" accept=".txt,.py,.c,.cpp,.sh,.js,.md,.json,.html,.css" on:change={importFile}/></label>
 {#each Object.keys(files).sort() as n}<div class="file"><button on:click={()=>load(n)}>{n}</button><button on:click={()=>remove(n)}>Eliminar</button></div>{:else}<p>No tienes archivos guardados.</p>{/each}
 <p>Para administrar los archivos de la máquina Linux, usa ls, cd, mkdir, cp y mv en la terminal.</p>
 {:else if tab==='cursos'}
 <h1>Manual interactivo</h1><p>Completa cada ejercicio en la terminal y marca tu progreso.</p>
 {#each lessons as l}<article><small>{l.area}</small><h2>{l.title}</h2><p>{l.desc}</p><pre>{l.cmd}</pre><div class="tools"><button on:click={()=>copy(l.cmd)}>Copiar comando</button><label><input type="checkbox" checked={!!done[l.id]} on:change={()=>toggle(l.id)}/> Completado</label></div></article>{/each}
 {:else}
 <h1>Cloudflare y DevOps</h1><p>Recursos oficiales para publicar proyectos, administrar DNS y conectar servicios. No se ha configurado ninguna cuenta ni servicio externo.</p>
 <article><h2>Cloudflare Pages</h2><p>Publica archivos estáticos de tu portafolio.</p><a href="https://developers.cloudflare.com/pages/" target="_blank" rel="noreferrer">Documentación Pages ↗</a></article>
 <article><h2>Workers</h2><p>Desarrolla servicios y APIs serverless.</p><a href="https://developers.cloudflare.com/workers/" target="_blank" rel="noreferrer">Documentación Workers ↗</a></article>
 <article><h2>Escritorio gráfico experimental</h2><p>Prueba la demostración oficial de Alpine; es un entorno distinto de tu Debian.</p><a href="https://webvm.io/alpine.html" target="_blank" rel="noreferrer">Abrir Alpine oficial ↗</a></article>
 {/if}
 <p role="status" class="status">{status}</p>
 </div><footer>Basado en WebVM · CheerpX · Uso personal · <a href="https://github.com/leaningtech/webvm" target="_blank" rel="noreferrer">Proyecto original</a></footer>
</section>
{/if}

<style>
 .launcher,.lab{font-family:system-ui,sans-serif;font-size:14px;line-height:1.5;box-sizing:border-box}
 .launcher{position:fixed;right:12px;top:12px;z-index:40;background:#f38020;color:#141414;border:0;border-radius:9px;padding:9px 14px;font-weight:800;cursor:pointer;box-shadow:0 4px 16px #0008}
 .lab{position:fixed;z-index:50;inset:12px 12px 12px auto;width:min(680px,calc(100vw - 24px));display:flex;flex-direction:column;background:#111827;color:#e5e7eb;border:1px solid #374151;border-radius:16px;box-shadow:0 12px 50px #000a;overflow:hidden}
 header{padding:16px;display:flex;justify-content:space-between;align-items:center;gap:8px;border-bottom:1px solid #374151}
 .brand{display:flex;align-items:center;gap:10px}.brand svg{width:40px;height:40px;flex:none}.brand strong{font-size:18px}.brand small{display:block;font-size:10px;letter-spacing:.08em;color:#fbbf86}
 nav,.tools{display:flex;gap:8px;flex-wrap:wrap;align-items:center}nav{padding:10px 16px;border-bottom:1px solid #374151}
 button{background:#273244;color:#f3f4f6;border:1px solid #475569;border-radius:8px;padding:8px 10px;cursor:pointer;font:inherit}button:hover,button.active{background:#f38020;color:#101827;border-color:#f38020}button:focus-visible,a:focus-visible,input:focus-visible,textarea:focus-visible{outline:2px solid #fbbf86;outline-offset:2px}
 .body{overflow:auto;padding:18px;flex:1;min-height:0}h1{font-size:26px;line-height:1.2;margin:8px 0 12px;font-weight:750}h2{font-size:17px;margin:5px 0;font-weight:700}p{margin:8px 0 14px;color:#cbd5e1}a{color:#fbbf86;text-decoration:underline}.eyebrow,article small{color:#fbbf86;font-weight:700;letter-spacing:.08em;font-size:11px}
 .tiles{display:grid;grid-template-columns:1fr 1fr;gap:10px;margin:16px 0}.tiles button{text-align:left;padding:16px;font-weight:700}.tiles small{display:block;font-weight:400;margin-top:6px}.progress{background:#1f2937;padding:12px;border-radius:10px;margin:16px 0}progress{width:100%;accent-color:#f38020;display:block;margin-top:7px}
 input:not([type=checkbox]),textarea{display:block;width:100%;box-sizing:border-box;background:#0b1220;color:#f3f4f6;border:1px solid #475569;border-radius:8px;padding:10px;margin:8px 0 12px;font:inherit}textarea{height:270px;resize:vertical;font-family:monospace;tab-size:4;line-height:1.6}label{display:block;color:#e5e7eb;margin-top:10px}input[type=checkbox]{accent-color:#f38020}.tools label{margin:0}.note{font-size:12px;color:#a5b4c7;margin-top:14px}.status{color:#fbbf86;min-height:18px}
 article{border:1px solid #374151;border-radius:12px;padding:14px;margin:12px 0;background:#172132}pre{white-space:pre-wrap;overflow-wrap:anywhere;background:#0b1220;padding:10px;border-radius:8px;font-size:12px;color:#9ee7b3;font-family:monospace}.file{display:flex;justify-content:space-between;gap:10px;margin:8px 0}footer{padding:10px 16px;border-top:1px solid #374151;font-size:11px;color:#a5b4c7}
 @media(max-width:480px){.lab{inset:6px;width:auto}.tiles{grid-template-columns:1fr}.body{padding:12px}h1{font-size:23px}nav{padding:8px}header{padding:10px}.launcher{top:7px;right:7px;font-size:12px}}
</style>
