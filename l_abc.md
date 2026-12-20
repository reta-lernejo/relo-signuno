---
layout: signuno
title: Alfabeto
js:
    - folio-0d
    - signuno-0b
css:
    - sign
---

<!--
https://www.sutton-signwriting.io/signmaker
-->

## Alfabeto

Signuno provizas tri alfabetojn: (a) minusklan por literumado, (b) majusklan, kiu aldone al la minuskla estas uzata por sintezi vortgestojn kaj (c) manlokan, kiun oni uzas por distanca komunikado kaj por ĥemiaj elementoj. Plurajn signojn oni povas memori per tio, ke aŭ la mano (minuskla alfabeto) aŭ la brakoj (manloka alfabeto) imitas la formon de la latina litero.

<!--
Dek literojn de la majuskla alfabeto oni uzas ankaŭ por esprimi ciferojn, sed kun turnita mano, t.e. la polmo malantaŭen.
--> 

Kelkaj signoj povas esprimi similajn literojn: ekz-e la mansignoj por supersignaj literoj estas la samaj kiel la koncernaj majusklaj literoj - kun kaj sen supersignoj (do ĉ, C kaj Ĉ havas la saman mansignon). Simile la manloka signo por y kaj ĵ, por ŭ kaj w estas la samaj.

Cetere oni certagrade povas esprimi kaj legi parolitajn literojn per la buŝo 
laŭ la pozicio de lipoj kaj lango. Sed multaj literoj montras similian buŝbildon. Do tio estas nur akompana helpo
por distingi vortojn kun samaj gestoj.

[x]minuskla []majuskla []manloka []buŝa
{: .elekto #abc}

Literumu: <input id="literumo" name="literumo" type="text" value="Zamenhof"/> [Ek]
{: .butonoj #literumu}
<span id="literum_signoj"></span>


<aside class="preview-pane" aria-live="polite">
  <img alt="Saluton!" src="assets/bld/S14c20.jpg" id="mano" class="preview-img">
  <!-- [Saluton!](assets/bld/S14c20.jpg){: #mano} -->
</aside>

<style>
    .signoj {
        display: flex;
        flex-direction: row;
        align-items: stretch;
    }
    .signo {
        padding: .2em;
        border-left: 1px dotted lightskyblue;
        border-right: 1px dotted lightskyblue;
    }
    .signo svg {
        vertical-align: middle;
    }
    #literum_signoj span {
        padding: 0.2em;
        display: inline-block;
        height: fit-content;
    }
    /* la span-elemento ricevu la museventon kaj fokuson, ne la ena SVG! */
    svg {
        pointer-events: none;
    }
    #mano {
        /*
        width: 60%;
        margin-left: 15%;
        */

        /* montru simplan grizan fonon, se mankas signobildo */
        display: block;
        aspect-ratio: 1 / 1; 
        background-color: rgba(200,200,200,0.7); 
        color: transparent; /* ne montru eraron */
        overflow: hidden;
    }
    .preview-pane {
        position: sticky;
        top: 0;
        z-index: 10;
        /*padding: 1em;
        background: #fff;*/
        width: 60%;
        margin-left: 15%;
    }
    .preview-pane img {
        display: block;
        /*width: 100%;
        height: auto;*/
        background: none;
        padding: .5em;
        border: 2px solid cornflowerblue;
    }
</style>

<div id="tbl_abc"></div>

<script>

    signune(montru_abc);
    elekte(montru_abc);
    butone(literumu);

    const literoj = "abcĉdefgĝhĥijĵklmnopqrsŝtuŭvwxyz";

/*
    const nombroj = {
        "D": "7",
        "E": "5",
        "I": "1",
        "K": "2",
        "M": "3",
        "N": "6",
        "O": "0",
        "P": "8",
        "R": "4",
        "T": "9"
    }
    */

    const mnemoniko = {
        "a": "A-brakoj",
        //"b": "B-brakoj",
        "c": "C-brako",
        "f": "frunto",
        "i": "I-brako",
        "k": "kubuto",
        "l": "L-brako",
        "m": "M-kubutoj",
        "n": "nazo",
        "r": "ree",
        "t": "T-manoj",
        "x": "X-brakoj",
        "v": "V-brakoj",
        "w": "W-kubutoj",
        "y": "Y-korpo"
    };

    function montru_abc(elekto,valoro) {
        const tbl_abc = ĝi("#tbl_abc");
        tbl_abc.textContent='';

        const tbl = kreu("table");
        let trl = kreu("tr");
        let trs = kreu("tr");

        // ĉiuj literoj de esperanta aboco
        for (const l of literoj) {
            // ni metas po 5 literojn en unu vicon
            if(trl.childElementCount>=5) {
                tbl.append(trl,trs);
                trl = kreu("tr");
                trs = kreu("tr");
            }
            // montru la nomon kaj signo(j)n de la litero
            let nom = "";
            let sgn = [];
            // minuskla/majuskla/manloka
            if (ĝi("#abc_0").checked) {
                nom += l;
                sgn.push(Gesto.sgn_elm[l]);
            }
            if (ĝi("#abc_1").checked) {
                const L = l.toUpperCase();
                nom += " "+L;
                sgn.push(Gesto.sgn_elm[L]);
            }
            if (ĝi("#abc_2").checked) {
                const mnm = mnemoniko[l];
                nom += ` [${l}${mnm?" - "+mnm:""}]`;
                const ms = Gesto.sgn_lokabc[l];
                sgn.push(Gesto.sgn_elm[ms]);
            }
            if (ĝi("#abc_3").checked) {
                const b = SuperaGesto.sgn_buŝ[l];
                if (b) sgn.push(b);
            }
            // se nenio estas elektita, forigu la tabelon
            if (!nom) {
                return;
            }

            // kreu tabelĉelon por la liternomo
            const lnom = kreu("td",{},nom);
            trl.append(lnom);

            // signoj (FSW)
            //const signoj = sgn.map((s) => kreu("span",{"class":"signo","data-fsw":s}));
            const signoj = sgn.map((s,i) => {
                // tabindex:0 = ni permesas navigi fokuson per klavaro
                const div = kreu("div",{"class":"signo","data-fsw":s, tabindex:0});
                //if (i == 0) {
                div.addEventListener("mousedown",(e) => e.target.focus({ focusVisible: true }) );
                div.addEventListener("focus",(e) => {
                    const fsw = e.currentTarget.dataset.fsw;
                    const lok = Gesto.fsw2lok(fsw);
                    const manbld = ĝi("#mano");
                    if (lok && manbld) {
                        manbld.src = `assets/bld/lok_${lok.substr(1)}.jpg`;
                    } else if (fsw && manbld) {
                        manbld.src = `assets/bld/${fsw}.jpg`;
                    }
                });
                //};
                return div;
            });
            const div = kreu("div",{"class":"signoj"});

            //kreu tabelĉelon por la litersignoj
            const td = kreu("td");
            div.append(...signoj);
            td.append(div);
            trs.append(td);
        }
        tbl.append(trl,trs);
        tbl_abc.append(tbl);
        montru_svg();
    }

    function montru_svg() {
        document.querySelectorAll("#tbl_abc .signo")
        .forEach((s) => {
            // traduku FSW al SVG
            const fsw = s.getAttribute("data-fsw");
            const svg = Gesto.fsw2svg(fsw);
            if (svg) {
            s.innerHTML = svg;
            }
        });
    }

    function literumu() {
        const ltr = ĝi("#literumo").value;
        console.log("literumi: "+ltr);

        let sgn = [[],[],[],[]];
        if (ĝi("#abc_0").checked) {
            for (l of ltr.toLowerCase()) {
                sgn[0].push(Gesto.sgn_elm[l]);
            }
        };
        if (ĝi("#abc_1").checked) {
            for (l of ltr.toUpperCase()) {
                sgn[1].push(Gesto.sgn_elm[l]);
            }
        };
        if (ĝi("#abc_2").checked) {
            for (l of ltr.toLowerCase()) {
                const ms = Gesto.sgn_lokabc[l];
                sgn[2].push(Gesto.sgn_elm[ms]);
            }
        };
        if (ĝi("#abc_3").checked) {
            for (l of ltr.toLowerCase()) {
                const b = SuperaGesto.sgn_buŝ[l];
                if (b) sgn[3].push(b);
            }
        };

        const sel = ĝi("#literum_signoj");
        sel.textContent="";
        let fokusita = false;

        sgn.forEach((_sgn,inx) => {
            // tabindex:0: ni permesas fokusi/navigi fokuson per klavaro
            const signoj = _sgn.map((s) => {
                const span = kreu("span",{"data-sgn":s,tabindex:0});
                //if (inx <= 1) {
                span.addEventListener("mousedown",(e) => e.target.focus({ focusVisible: true }) );
                span.addEventListener("focus",(e) => {
                    const fsw = e.currentTarget.dataset.sgn;
                    const lok = Gesto.fsw2lok(fsw);
                    const manbld = ĝi("#mano");
                    if (lok && manbld) {
                        manbld.src = `assets/bld/lok_${lok.substr(1)}.jpg`;
                    } else if (fsw && manbld) {
                        manbld.src = `assets/bld/${fsw}.jpg`;
                    }
                });
                //};
                return span;
            });
            const div = kreu("div");
            div.append(...signoj);
            div.childNodes.forEach((e) => sign_render(e));
            sel.append(div);
            if (!fokusita // && inx <= 1 
                && div.children.length) {
                div.firstChild.focus({ focusVisible: true});
                fokusita = true;
            }
        });
    }

</script>
