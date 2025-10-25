<!DOCTYPE html>
<html>
<head>
    <meta charset='utf-8'>
    <meta http-equiv='X-UA-Compatible' content='IE=edge'>
    <title>Quiz para programadores</title>
    <meta name="description" content="Um quiz interativo  para testar seu conhecimentos">
    <link rel='stylesheet' type='text/css' media='screen' href='main.css'>
    <script src='main.js'></script>
</head>
 
<body>

    <main>
   <header>

   </header>

<main>

<h1>Teste seus conhecimentos em técnologia </h1>
    
     
</section>

<!--Pergunta 01: Multipla escolha-->

<section>

<h2>Pergunta 01: Qual a linguagem é usada para estruturar paginas da Web??</h2>
<form>
    <input type="radio" value="Python" id="p1a" name="Pergunta 01">
    <label for="p1a">Python </label>
<br>
      <input type="radio" value="html" id="p1b" name="Pergunta 01">
    <label for="p1b">html</label>
 <br>  
     <input type="radio" value="css" id="p1c" name="Pergunta 01">
    <label for="p1c">css </label>
<br>
    <input type="radio" value="Javascript" id="p1c" name="Pergunta 01">
    <label for="p1c">Javascript </label>

</form>

</section>

 <!--Pergunta 02: Texto-->
 <section>
    <h2> Pergunta 02: Na URL https://www.google.com p trecho "google.com é o ?  ________" </h2>
<form>

<input type="text" id="p2" name="Pergunta 02">
    <placeholder="Digite sua resposta...>
</form>

</section>

<!--Pergunta 03: senha-->
<h2>Pergunta 03: escreva uma senha forte</h2>
<section>
<form>
    <input type="password" id="p3" name="pergunta03" placeholder="Digite uma senha">
</form>
</section>

<!--Pergunta 04: senha-->

<h2>Pergunta 04: Em que ano HTML lançou sua primmeira versão? </h2>

<section>

<form>
    <input type="date" id="p4" name="Pergunta 04"

</form>
</section>

<!--Pergunta 05: Seleção Multipla-->

<section>
    <h2>Pergunta 05: Quais dessas técnologias são consideradaas linguagens de programação ??</h2>
<form>
    <input type="checkbox" id="p5a" name="Pergunta05" value="Javascript"
    <label for="p5a">Javascript</label>
    
    <input type="checkbox" id="p5b" name="Pergunta05" value="Java"
    <label for="p5b">Java</label>
    
    <input type="checkbox" id="p5c" name="Pergunta05" value="html"
    <label for="p5c">html </label>
    
    <input type="checkbox" id="p5d" name="Pergunta05" value="css"
    <label for="p5d">css</label>
    
</form>

    </section>


    <!--Pergunta 06: Upload de arquivo-->

    <h2> Pergunta 06: Faça o upload de um arquivo contendo códogp HTML
    </h2>
    <section>
        <form>
<input type="file" id="p6" name="Pergunta06"
        </form>
    </section>
    
<!--Pergunta 07: Menu suspenso -->

  
    <section>
         <h2> Pergunta 07: Selecione o atributo do input que define o seu tipo: 
    </h2>
        <form>
<select name="Pergunta07" id="p7">
<option value="id">id</option>
<option value="type">type</option>
<option value="placeholder">placeholder</option>


</select>

<!--Pergunta 07: Menu suspenso -->



        </form>
    </section>
    
    


<!--Pergunta 08: Imagem -->

    <h2> Pergunta 08 : Qual a linguagem de programação é repressentada pelo logotipo abaixo??  </h2>

    <section>
<figure>
    <img src="jsc.png" alt="Logotipo de uma linguagem de programação"<br>
    <figcaption>
        Figura 01: Logotipo de uma linguagem
    </figcaption>
    </figure>
   <input type="text" id="P8" name="Pergunta08"
   placeholder="Digite sua resposta...">

   </section>

<!--Tabela de Pontuação-->
<section>
<h2> --Tabela de Pontuação--</h2>
<table border="1"> 
   <thead>
<tr>
    <th> Pontuação </th>
    <th>Avaliação </th>
</tr>
   </thead>
   <tbody> </tbody>
<tr>
    <td> 0-2 </td> <br>
    <td>não desista!! cada tentativa é uma oportunidade de você aprender </td> 
</tr>
    <br>

<tr> 
    <td> 3-4 </td> <br>
    <td> Você ainda precisa melhorar</td>
   
</tr>
<br>
<tr>
    <td> 5-7 </td>
    <br>
       <td>Bom, Seu conhecimento em programação está satisfatório</td> 
</tr>

    <br>

 <tr>

  <td> 8 </td>
    <br>
       <td>Perfeito!! Você está muito bem informado sobre programação </td> 

</tr>

 </tbody>
 <tfoot>
    <tr>
        <td colspan="2"> Boa Sorte na proxima, estude mais para mmelhorar</td>
    </tr>

 </tfoot>

</table>

</section>

<!--Listas de respostas-->
<section>
<h2> Verifique suas respostas</h2>
<ol>
    <li>  HTML  </li>
    <li> Domínio </li>
    <li> Abnt2208</li>
    <li> 1991 </li>
    <li> Javascript, Java </li>
    <li> Arquivo deve ter extensão em html </li>
    <li> Type </li>
    <li> Javascript </li>
</ol>

</section>

<!--Formulario de feedback-->

    </main>


</body>
</html>
