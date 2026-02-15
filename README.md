# CursoAlura
Curso lógica de programação -  Alura 
//Primeiro Desafio curso de Lógica de Programação 
alert("Seja Bem-Vindo(a)! ao nosso Site !!");

function minhaCarta(){
let nome = prompt("Digite seu nome:");
let idade = prompt("Digite sua idade:");
let mensagemDeErro = ("Você não tem idade para tirar a carta!!");

if(idade >= 18){

    alert("Olá "+ nome +" Você já tem idade para titar carta !!");
    return;

}else{

    alert(mensagemDeErro);
    minhaCarta();
}

}
minhaCarta();
