<script lang="ts">
  import SiteHeader from '$lib/components/site/page/SiteHeader';
  import NavLink from '$lib/components/site/page/NavLink';
  import ProjectShelf from '$lib/components/site/projects/ProjectShelf';
  import Art from '$lib/components/primitives/media/Art';
  import { library } from '$lib/projects/library.svelte';
  import { links } from '$lib/router.svelte';
  import { session } from '$lib/workspace/session.svelte';
  import { SAMPLES } from '$lib/picture/samples';
  const palettes = [
    {name:'Electric',body:'#BFFF00',hue:'0deg'},
    {name:'Tropical',body:'#3CD9B7',hue:'55deg'},
    {name:'Sunset',body:'#FF846D',hue:'310deg'},
    {name:'Cosmic',body:'#AF93FF',hue:'190deg'}
  ];
  let palette = $state(0);
</script>
<SiteHeader>
  <NavLink href="https://qlearmind.com/build/">Qbuild</NavLink>
  <NavLink href={links.projects}>Projects</NavLink>
  <NavLink href="#features">Features</NavLink>
</SiteHeader>
<main class="qm">
  <section class="hero">
    <div class="hero-copy">
      <div class="eyebrow"><span></span> QLEARMIND CREATIVE LAB / 01</div>
      <h1>From pixels to<br/><em>possibilities.</em></h1>
      <p class="intro">Meet Qameleon. Turn your artwork into editable vector shapes, change its colours and take it anywhere.</p>
      <div class="actions"><button class="primary" onclick={session.choose}>Choose an image <span aria-hidden="true">↗</span></button><a class="secondary" href="#samples">Try a sample</a></div>
      <p class="meta">PNG · JPG · WebP &nbsp; / &nbsp; No account · No upload · Free</p>
    </div>
    <div class="studio" style:--qm-hue={palettes[palette].hue}>
      <div class="studio-top"><span><i></i> QAMELEON / Colour lab</span><span>01 — 04</span></div>
      <div class="artwork"><Art name="chameleon" label="Original colourful chameleon illustration"/><div class="badge">CHROMATIC STUDY / 01</div></div>
      <div class="palette"><div><strong>{palettes[palette].name}</strong><small>Tap to transform</small></div><div class="swatches">{#each palettes as p,i}<button aria-label={p.name + ' palette'} aria-pressed={palette===i} onclick={()=>palette=i} style:background={p.body}></button>{/each}</div></div>
    </div>
  </section>
  <section class="sample-section" id="samples">
    <div class="section-top"><div><p class="kicker">01 / EXPERIMENT</p><h2>Make something move beyond pixels.</h2></div><p>Explore four original studies in shape, colour and gradients. Choose any image to trace and edit. Detailed studies may take longer.</p></div>
    <div class="sample-grid">{#each SAMPLES as sample,i}<button class="sample" onclick={()=>session.trySample(sample)}><div><Art name={sample}/></div><span><strong>{['Chromatic fauna','Form study','Botanical study','Optical orbit'][i]}</strong><small>Trace ↗</small></span></button>{/each}</div>
  </section>
  {#if library.cards.length}
    <ProjectShelf title="Recent projects" limit={4}>
      {#snippet aside()}<NavLink href={links.projects}>See all {library.cards.length}</NavLink>{/snippet}
      Your work stays saved in this browser. <NavLink onclick={library.backUp}>Back up projects</NavLink>
    </ProjectShelf>
  {/if}
  <section class="features" id="features">
    <div class="section-top"><div><p class="kicker">02 / THE WORKFLOW</p><h2>Trace. Refine. Make it yours.</h2></div><p>Start simple, then explore the details. Qameleon uses a local WebAssembly tracing engine.</p></div>
    <div class="feature-grid">
      <article><div class="mini comparison"><Art name="chameleon"/><div class="pixel-side"><Art name="chameleon"/></div><span class="divider"></span><small class="left-label">IMAGE</small><small class="right-label">DETAIL</small></div><p class="kicker">01</p><h3>Trace with precision</h3><p>Compare pixels and paths. Adjust detail, quality and palette to suit the artwork.</p></article>
      <article><div class="mini edit-demo"><Art name="sprout"/><div class="selection-box"><i></i><i></i><i></i><i></i></div><div class="demo-palette"><b></b><b></b><b></b><b></b></div></div><p class="kicker">02</p><h3>Edit real shapes</h3><p>Select, recolour, name, group or remove individual paths. Adjust fills and gradients.</p></article>
      <article><div class="mini export-demo"><Art name="orbit"/><div class="format-card"><small>EXPORT FORMAT</small><b>SVG</b><span>PNG · JPG · WebP</span></div></div><p class="kicker">03</p><h3>Export your way</h3><p>Download editable SVG or raster formats. Open SVG in your preferred vector editor.</p></article>
    </div>
  </section>
  <section class="privacy">
    <div><p class="kicker">03 / YOUR WORK, YOUR DEVICE</p><h2>Creativity without an upload.</h2><p>Processing happens in your browser. Your projects remain local, and you can back them up. No subscription, no account, no watermark.</p><button class="primary" onclick={session.choose}>Start tracing ↗</button></div>
    <div class="privacy-card"><div class="status"><span></span> LOCAL WORKSPACE</div><div class="privacy-icon"><svg viewBox="0 0 96 96" aria-hidden="true"><path d="M48 7 80 19v24c0 21-12 35-32 46C28 78 16 64 16 43V19Z" fill="none" stroke="#BFFF00" stroke-width="3"/><path d="M34 46v-9a14 14 0 0 1 28 0v9" fill="none" stroke="#BFFF00" stroke-width="4"/><rect x="28" y="44" width="40" height="28" rx="4" fill="#BFFF00"/><circle cx="48" cy="56" r="4" fill="#101C16"/><path d="M48 57v7" stroke="#101C16" stroke-width="3"/></svg></div><strong>100%<br/>browser processing</strong><p>Nothing needs to leave your device.</p><a href={links.projects}>Open my projects →</a></div>
  </section>
  <section class="faq"><p class="kicker">04 / GOOD TO KNOW</p><h2>Before you start.</h2><details><summary>Which images trace best?</summary><p>Logos, flat illustrations, lettering and icons generally produce fewer and cleaner shapes. Photos can need many more paths and look like illustrations rather than photographic originals.</p></details><details><summary>Is the SVG truly editable?</summary><p>Yes. The tracer generates vector geometry, with colours and gradients as SVG fills; text is outlined rather than recovered as live text.</p></details><details><summary>Can I use it offline?</summary><p>The standalone HTML build can run offline. This hosted page requires its initial load. Saved projects are browser-local; export a backup before clearing site data.</p></details><details><summary>Who made the tracing engine?</summary><p>Qameleon is a Qlearmind adaptation of the open-source VectorRabbit project by Cassidy Bridges. The original MIT license is retained. <a href="https://github.com/off-by-some/VectorRabbit">View upstream source.</a></p></details></section>
  <footer><span><strong>QAMELEON</strong> / by <a href="https://qlearmind.com/">Qlearmind</a></span><span>2027 · Beta 0.1 · <a href="https://github.com/off-by-some/VectorRabbit/blob/main/LICENSE">MIT upstream license</a></span></footer>
</main>
<style>
  .qm{font-family:'Space Grotesk',system-ui,sans-serif;background:#F5F7F2;color:#101C16;--lime:#BFFF00;--ink:#101C16}
  .hero,.sample-section,.features,.privacy,.faq{padding:clamp(2rem,5vw,4.4rem) clamp(1.25rem,6vw,6rem)}
  .hero{background:#101C16;color:#F5F7F2;display:grid;grid-template-columns:1fr .9fr;align-items:center;gap:clamp(2rem,6vw,5rem);min-height:570px}
  .eyebrow,.kicker,.meta,.studio-top,.status{font-size:.7rem;font-weight:700;letter-spacing:.115em;text-transform:uppercase}
  .eyebrow{color:#BFFF00;display:flex;align-items:center;gap:.55rem}.eyebrow span,.studio-top i,.status span{display:inline-block;border-radius:50%;width:.55rem;height:.55rem;background:#BFFF00}
  h1{font-size:clamp(3.1rem,7.2vw,6.6rem);letter-spacing:-.07em;line-height:.98;margin:1.05rem 0 1.4rem;font-weight:700}
  h1 em{font-style:normal;color:#BFFF00} .intro{font-size:clamp(1rem,1.65vw,1.35rem);line-height:1.55;max-width:25rem;color:#C6D2C8}
  .actions{display:flex;flex-wrap:wrap;gap:.65rem;align-items:center;margin:1.7rem 0 .9rem}
  button,.secondary{cursor:pointer} .primary{background:#BFFF00;color:#101C16;padding:.85rem 1.2rem;border-radius:.45rem;font-weight:700;display:inline-flex;gap:1.4rem;align-items:center;border:1px solid #BFFF00}
  .primary:hover{background:#d2ff4d}.secondary{border:1px solid #788779;padding:.85rem 1rem;border-radius:.45rem;font-weight:600}.secondary:hover{border-color:#BFFF00}
  .meta{color:#9FAFA1;line-height:1.6;font-size:.65rem}
  .studio{padding:.7rem;background:#F5F7F2;color:#101C16;border-radius:.7rem;box-shadow:0 16px 70px #0005}.studio-top{display:flex;justify-content:space-between;padding:.45rem .4rem .7rem;letter-spacing:.065em;font-size:.65rem}.studio-top i{background:#306C4C;margin-right:.2rem}.artwork{position:relative;aspect-ratio:4/3;border-radius:.5rem;overflow:hidden;background:radial-gradient(ellipse at 53% 38%,#304739 0%,#182D23 48%,#101C16 100%)}.badge{position:absolute;left:.65rem;top:.55rem;font-size:.57rem;color:#E6F5D3;letter-spacing:.14em;font-weight:700}.palette{display:flex;align-items:center;justify-content:space-between;padding:.8rem .45rem .35rem;gap:1rem}.palette small{display:block;font-size:.62rem;color:#52635A}.swatches{display:flex;gap:.35rem}.swatches button{width:clamp(1.35rem,2.8vw,2.2rem);aspect-ratio:1;border-radius:50%;border:2px solid transparent}.swatches button[aria-pressed=true]{outline:2px solid #101C16;outline-offset:2px}.swatches button:hover{transform:scale(1.1)}
  .section-top{display:flex;justify-content:space-between;align-items:end;gap:2rem;margin-bottom:2rem}.section-top>p{max-width:17rem;color:#52635A;font-size:.86rem;line-height:1.5}.kicker{color:#306C4C;margin-bottom:.55rem}
  h2{font-size:clamp(2rem,4vw,3.5rem);line-height:1.04;letter-spacing:-.05em;max-width:27rem}
  .sample-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:1rem}.sample{padding:.45rem;background:#fff;border:1px solid #D9DFD4;border-radius:.65rem;text-align:left}.sample:hover{border-color:#306C4C;box-shadow:0 8px 20px #101c1615}.sample>div{aspect-ratio:4/3;border-radius:.35rem;overflow:hidden;background:#101C16}.sample>span{display:flex;justify-content:space-between;gap:.4rem;padding:.55rem .35rem;font-size:.78rem}.sample small{font-size:.64rem;color:#306C4C}
  .features{background:#E7EDE3}.feature-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem}.feature-grid article{padding:1.1rem;border-radius:.6rem;background:#F5F7F2;border:1px solid #D6DED4}.mini{height:10rem;display:grid;place-items:center;position:relative;background:#101C16;border-radius:.45rem;margin-bottom:1.4rem;overflow:hidden}.feature-grid h3{font-size:1.35rem;letter-spacing:-.035em;margin-bottom:.45rem}.feature-grid article>p:last-child{font-size:.85rem;line-height:1.5;color:#52635A}
  .mini.comparison,.mini.edit-demo,.mini.export-demo{display:block;background:#14241b}.mini :global(svg){object-fit:contain}
  .pixel-side{position:absolute;inset:0 50% 0 0;overflow:hidden;filter:blur(.65px) saturate(.85)}.pixel-side :global(svg){width:200%;max-width:none}.divider{position:absolute;top:0;bottom:0;left:50%;width:1px;background:#BFFF00;box-shadow:0 0 0 2px #101c1655}
  .divider::after{content:'↔';position:absolute;top:50%;left:0;transform:translate(-50%,-50%);padding:.3rem .45rem;background:#BFFF00;color:#101C16;font-weight:700;border-radius:50%}
  .left-label,.right-label{position:absolute;bottom:.4rem;background:#101C16df;color:#fff;font-size:.58rem;padding:.2rem .4rem;letter-spacing:.07em;border-radius:.18rem}.left-label{left:.4rem}.right-label{right:.4rem}
  .selection-box{position:absolute;inset:18% 25% 18% 20%;border:1px solid #BFFF00}.selection-box i{position:absolute;width:5px;height:5px;border:1px solid #101C16;background:#BFFF00;top:-3px;left:-3px}.selection-box i:nth-child(2){left:auto;right:-3px}.selection-box i:nth-child(3){top:auto;bottom:-3px}.selection-box i:nth-child(4){top:auto;bottom:-3px;left:auto;right:-3px}
  .demo-palette{position:absolute;bottom:.55rem;right:.55rem;display:flex;gap:3px;background:#F5F7F2;padding:.3rem;border-radius:.18rem}.demo-palette b{width:.8rem;height:.8rem;background:#BFFF00}.demo-palette b:nth-child(2){background:#4CA786}.demo-palette b:nth-child(3){background:#AE9CEC}.demo-palette b:nth-child(4){background:#F4C66B}
  .format-card{position:absolute;bottom:.6rem;right:.65rem;min-width:4.8rem;background:#F5F7F2;color:#101C16;border-radius:.25rem;padding:.5rem .65rem;box-shadow:0 3px 12px #0006}.format-card small,.format-card span{display:block;font-size:.46rem;letter-spacing:.06em;color:#536458}.format-card b{font-size:1.3rem;line-height:1.1}
  .privacy-icon{max-width:4rem;margin:1rem 0}.privacy-icon svg{width:100%;height:auto}
  .privacy{background:#101C16;color:#F5F7F2;display:grid;grid-template-columns:1fr .65fr;gap:3rem;align-items:center}.privacy .kicker{color:#BFFF00}.privacy p:not(.kicker){max-width:25rem;line-height:1.55;color:#C6D2C8;margin:1rem 0 1.5rem}.privacy-card{background:#27372D;border:1px solid #43594A;border-radius:.8rem;padding:1.5rem}.privacy-card .status{color:#BFFF00}.privacy-card strong{font-size:1.8rem;line-height:1.1}.privacy-card a{font-weight:700;color:#BFFF00}.privacy-card p{font-size:.8rem}
  .faq{max-width:70rem;margin:auto}.faq h2{margin-bottom:1.6rem}.faq details{border-top:1px solid #CAD5C9;padding:1rem 0}.faq summary{cursor:pointer;font-weight:700}.faq details p{padding-top:.5rem;color:#52635A;font-size:.85rem;line-height:1.5}.faq a{text-decoration:underline}footer{display:flex;gap:1rem;justify-content:space-between;flex-wrap:wrap;background:#101C16;color:#D5DED2;padding:1.25rem clamp(1.25rem,6vw,6rem);font-size:.7rem}footer a{text-decoration:underline}
  @media(max-width:850px){.hero,.privacy{grid-template-columns:1fr;min-height:0}.hero{gap:2rem}.studio{max-width:560px}.section-top{align-items:start;flex-direction:column;gap:.7rem}.sample-grid{grid-template-columns:repeat(2,1fr)}.feature-grid{grid-template-columns:1fr}.mini{height:10rem}.privacy{gap:1.5rem}.hero h1{font-size:clamp(3.5rem,11vw,5.7rem)}}
  @media(prefers-reduced-motion:no-preference){.sample,.swatches button,.primary{transition:transform .2s,box-shadow .2s,background .2s}}
</style>
