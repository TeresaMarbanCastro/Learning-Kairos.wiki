
Cuando se plantea un ejercicio, parece muy intuitivo intentar resolver lo máximo posible por CSS para no cargar el JS. No obstante, hay que tener cuidado.
Como aprendizaje de estos días, aunque yo pensaba que reducir la cantidad de líneas de código de JS era una buena idea, ayer me di cuenta de la importancia de planificar y tener claro lo que es estilo y funcionalidad y crear CSS y JS en base a eso. Además, me pareció más fácil el desarrollo de TDD cuando el código no depende de estilos. 
Ejemplo: Ayer intenté cambiar de posición un elemento usando un atributo de estilo (position, right) pero no conseguí sacar el test correctamente:

INDEX.HTML> 
      > <div class="firstContainer">
>           <p class="text" id="text">What's up?</p>
>       </div>
>       <button type="button" class="button__right">GO RIGHT</button>
>       <button type="button" class="button__left">GO LEFT</button>

APP.JS
> function startApp(){
> var first = document.getElementById('text').innerHTML;
> var buttonright = document.querySelector('.button__right');
> var buttonleft = document.querySelector('.button__left');
> function goRight() {    
>    document.getElementById('text').style.right = "-500px";
> }
> buttonright.addEventListener('click', goRight);
> function goLeft() {    
>     document.getElementById('text').style.right = "100px";
>  }
>  buttonright.addEventListener('click', goLeft);
> }

APPSPEC.JS
> describe("the application", function(){
>     it("moves the text to the right", function(){
>         startApp();
>         var firstHTML = document.getElementById('text').style.right;
>         var buttonright = document.querySelector('.button__right');
>         buttonright.click()
>         expect(firstHTML).toEqual("-500px");
>         
>     })
>     it("moves the text to the left", function(){
>         startAoo();
>         var firstHTML = document.getElementById('text').style.right;
>         var buttonleft = document.querySelector('.button__left');
>         buttonleft.click()
>         expect(firstHTML).toEqual("0");
>     });

> });