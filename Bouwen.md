
### uitleg JS zoekbalk

Als eerste heb ik mijn HTML en CSS geschreven. Vervolgens heb ik JS geschreven. In mijn javaScript gebruik ik de event 'onclick' Ik heb dus als eerst icon en container geselecteerd, vervolgens de function opgeschreven, als laats heb ik de classist getoggeld. 

``` JS
<script>
        let icon = document.querySelector(".icon");
        let container = document.querySelector(".container");

        icon.onclick = function () {
          container.classList.toggle("active");
        };
      </script>
    </section>

```

Zoals je op de plaatjes kunt zien veranderd de width wanneer je op de zoek icon klikt. Op die manier kan je er uiteindelijk ook in schrijven. Alleen de 'input type text' er nog in, dan kan je er daadwerkelijk in schrijven. 

<img width="103" alt="Scherm­afbeelding 2023-12-15 om 09 34 19" src="https://github.com/BibekMA/fix-the-flow-interactive-website/assets/144009662/aa940203-bf07-4a4d-ac39-bb8e1d923c02">

<img width="337" alt="Scherm­afbeelding 2023-12-15 om 09 34 28" src="https://github.com/BibekMA/fix-the-flow-interactive-website/assets/144009662/69d39191-21e7-478b-9991-b04a743e766e">



### uitleg Hamburger-menu

``` JS
<script>
      const hamburger = document.querySelector(".hamburger");
      const navMenu = document.querySelector(".nav-menu");

      hamburger.addEventListener("click", () => {
        hamburger.classList.toggle("active");
        navMenu.classList.toggle("active");
      });
    </script>
```

<img width="65" alt="Scherm­afbeelding 2023-12-15 om 10 40 47" src="https://github.com/BibekMA/fix-the-flow-interactive-website/assets/144009662/6093e297-ba35-448a-af1d-8f1f33d3a3a8">

<img width="373" alt="Scherm­afbeelding 2023-12-15 om 10 40 55" src="https://github.com/BibekMA/fix-the-flow-interactive-website/assets/144009662/cbe607e7-f03b-42ad-9f99-49f1d3c19644">





