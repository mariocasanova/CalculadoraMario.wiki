Welcome to the DiariMario wiki!

**_Recorda_**

* `git add "nomFitxer"` > Per guardar els canvis

*   `git commit -m "missatge"` > Crea un commit per tindre presència dels canvis

*   `git push -u origin "branca"` > Per pujar els canvis al repositori remot

***
### 1.Crearem una carpeta per al nostre repositori local.
* `mkdir CalculadoraMario`
***
### 2.Inicialitzarem el git dins la carpeta

* `git init`
* `ls -al` > Comprovarem que tinguem el **.git**

![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_023.png)
***

### 3.Crearem un nou archiu README.md, i l'obrirem
* `touch README.md` > L'editarem amb l'enllaç al nostre repositori per exemple.

![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_024.png)
***

### 4.Afegirem canvis, els guardarem i afegirem el nostre repositori local en remot
* `git remote add origin` **[**`url repositori`**]** > D'aquesta manera conectarem el repositori local al remot.


![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_025.png)
***

### 5.Crearem la carpeta imatges, per afegir imatges de procediment, de disseny, ...
* `mkdir images` > L'instrucció `mkdir` crea una carpeta alli on siguis.

![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_027.png)

### 6.Pujar els canvis al remot
![alt text](https://github.com/mariocasanova/DiariMario/blob/master/images/Selecci%C3%B3_048.png)
***

### 7.Crearem un index en el qual afegirem el `codi html`
![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_028.png)
***
* Iniciem l'index, amb el seu codi 

```javascript
<!DOCTYPE html>
<html>
  <head>
    <title>Mario Casanova Aige</title>
  </head>
  <body bgcolor="#E6E6FA">
  </body>
</html>
```
### 8.Seguidament guardarem els canvis i realitzarem un push
* `git push -u origin master` > Per pujar els canvis del remot al local on `master` es la rama actual
![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_029.png)
***

### 9.Crearem un nou arxiu, `calculadora.js` on possarem tota la llogica i farem referència desde l'index
* Seguidament guardarem els canvis


![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_030.png)

* Codi index > 
```javascript
<html>
<head>
  <meta charset="utf8">
 <title>Mario</title>
 <link type="text/css" href="estil.css" rel="stylesheet">
<script type="text/javascript" src="calculadora.js"></script>   Aquesta linea fa referència al nostre `.js`
```

* Guardem els canvis 


![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_031.png)
***

### 9. Afegirem la llogica dins el `.js` i ho guardarem
![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_051.png)

```javascript
//nomes numeros
function solnumeros(e){
    key=e.keyCode || e.which;
    teclat=String.fromCharCode(key);
    numeros="0123456789";
    especials="8-37-39-46";
    tecla_especial=false;
    for(var i in especials){
        if(key==especials[i]){
            tecla_especial=true;
        }
    }
    if(numeros.indexOf(teclat)==-1 && !tecla_especial){
        return false;
    }
}

//per assignar cada valor
function retornar(num){
    var anterior=document.fo.valors.value;
    document.getElementById("valors").value=anterior+num;
}

//per eliminar ultim caracter

function eliminar(){
    var anterior=document.fo.valors.value;
    var nouvalor=anterior.substring(0,anterior.length-1);
    document.getElementById("valors").value=nouvalor;
}

// per eliminar tot
function eliminar_tot(){
    document.fo.valors.value="";
}

//para  validar los signos
function comprobar(num){ 
var anterior = document.fo.valors.value;
if(anterior==""){
document.fo.valors.value="";
}else{    
    var anterior = document.fo.valors.value;
    document.getElementById("valors").value=anterior+num;
    aixo=document.fo.valors.value;

    record=0; 
    igual=1; 
    var lletraRecord 
    var b=0 
    var lletra="" 

    for (a=1;aixo.length;a++){      
    if (aixo.charAt(a)=="+" || aixo.charAt(a)=="-" || aixo.charAt(a)=="*" || aixo.charAt(a)=="/" || aixo.charAt(a)=="."){ 
    igual=igual+1; 
    lletra=aixo.charAt(a);
    }else{ 
         if(igual>record){record=igual;lletraRecord=lletra} 
            igual=1 
         } 
         b=a 
    }
    if(igual>record){
      record=igual;
      lletraRecord=lletra;
    } 
    if (record>2){
        var anterior = aixo;
        var nouvalor = anterior.substring(0, anterior.length-1);
        document.getElementById("valors").value=nouvalor;
        record=0;
	b=0;
	igual=1;
	lletra="";
	lletraRecord="";
    }     
} 
}
function calcular(){
    var resultat=eval(document.fo.valors.value);
    if(resultat=="Infinity"){
        document.fo.valors.value="No es pot dividir entre zero";
    }else{
        document.fo.valors.value=resultat;
    } 
}

```
***

### 10.Crearem una nova branca `index`
![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3_052.png)

* On afegirem codi html

```javascript
<html>
<head>
  <meta charset="utf8">
 <title>Mario</title>
 <link type="text/css" href="estil.css" rel="stylesheet">
 <script type="text/javascript" src="script.js"></script>

<style>
input[type=button],input[type="text"]{
  width: 100%;
  height: 100%;
  font-size: 30px;
}
table,form{
  width: 500px;
  height: 400px;
  margin: 0 auto;
}
footer{
  text-align: center;
  font-size: 16px;
}
</style>
</head>
<body>
<form name="fo">
  <h1>Calculadora Bàsica</h1>
  <table class="calculadora">
    <tr>
      <td colspan="5"><input type="text" name="valors" id="valors" onkeypress="return solnumeros(event)"></td>
    </tr>
    <tr>
      <td><input type="button" value="7" onClick="retornar(value)"></td>
      <td><input type="button" value="8" onClick="retornar(value)"></td>
      <td><input type="button" value="9" onClick="retornar(value)"></td>
      <td><input type="button" value="+" onclick="comprobar(value)"></td>
      <td><input type="button" value="-" onclick="comprobar(value)"></td>
    </tr>
    <tr>
      <td><input type="button" value="4" onClick="retornar(value)"></td>
      <td><input type="button" value="5" onClick="retornar(value)"></td>
      <td><input type="button" value="6" onClick="retornar(value)"></td>
      <td><input type="button" value="*" onclick="comprobar(value)"></td>
      <td><input type="button" value="/" onclick="comprobar(value)"></td>
    </tr>
    <tr>
      <td><input type="button" value="1" onClick="retornar(value)"></td>
      <td><input type="button" value="2" onClick="retornar(value)"></td>
      <td><input type="button" value="3" onClick="retornar(value)"></td>
      <td><input type="button" value="<-" onclick="eliminar()"></td>
      <td><input type="button" value="C" onclick="eliminar_tot()"></td>
    </tr>
    <tr>
      <td colspan="2"><input type="button" value="0" onClick="retornar(value)"></td>
      <td></td>
      <td colspan="2"><input type="button" value="=" onclick="calcular()"></td>
    </tr>
  </table>
</form>
<br><br><br><br><br>
<footer>
      Realitzat per  <a href="https://github.com/mariocasanova/CalculadoraMario">Mario Casanova Aige</a>
  </footer>
</body>
</html>
```

* I guardarem els cambis

** `git add *`

** `git commit -m "Miss"`

** `git push -u origin [branca-actual]`


### 12. Afegirem imatges de procediment, i disseny a la carpeta creada incialment 
* Instruccio > `mkdir [nom-carpeta]`

![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3n_002.png)

* Afegim diferents imatges dins la carpeta i guardem el procediment.

![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3n_003.png)

* Cambiem el codi per un mes entenedor, al `index.html` nova plantilla.

![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3n_004.png)

* Actualitzem imatges

![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3n_005.png)

* Afegim diferents enllaços i imatges

![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3n_007.png)

* Disseny acabat

### 13. També afegirem uns estils `estils.css`

```javascript
    .calculadora{
      display:block;
      margin:0 auto;
      padding:20px;
      background-color:#2980b9;
      width:300px;
      height:500px;
      border-radius: 25px;
    }
    .calculadora td button{
      display:block;
      width:70px;
      height: 70px;
      font-size: 25px;
    }
```
### 13. Un cop afegit realitzarem un merge amb la master 
![alt text](https://github.com/mariocasanova/CalculadoraMario/blob/master/images/Selecci%C3%B3n_001.png)

#### En aquest moment ja tens la calculadora llesta amb
* Un `index.html` amb tots els enllaços i la vista
* Un `estil.css`que pinta la vista amb mes bona cara
* Un `script.js`que controla tota la llogica 

- [x] Commits 20/20
- [x] Branques 4/4
- [ ] Issues 3/4

* Nota > No estan totes les imatges, ja que tambè e realitzat mès branques perquè al principi no em funcionava el codi inici, i vaig buscar un altre exemple de calculadora per internet

Wiki realitzada per :+1: [Mario Casanova](https://github.com/mariocasanova/CalculadoraMario) :+1:
