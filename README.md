# netflix
const campoSenha = document.querySelector("#campo-senha");
const numeroSenha = document.querySelector(".parametro-senha__texto");
const botoes = document.querySelectorAll(".parametro-senha__botao");
const checkboxes = document.querySelectorAll(".checkbox");
const barraForca = document.querySelector(".forca");
const textoEntropia = document.querySelector(".entropia");

const botaoGerar = document.querySelector("#gerar");
const botaoCopiar = document.querySelector("#copiar");

let tamanhoSenha = 12;
numeroSenha.textContent = tamanhoSenha;

// Runas (caracteres)
const maiusculas = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const minusculas = "abcdefghijklmnopqrstuvwxyz";
const numeros = "0123456789";
const simbolos = "!@#$%&*?";

botoes[0].addEventListener("click", diminuir);
botoes[1].addEventListener("click", aumentar);

checkboxes.forEach(cb=>{
    cb.addEventListener("change", gerarSenha);
});

campoSenha.addEventListener("input", analisarSenha);

botaoGerar.addEventListener("click", gerarSenha);

botaoCopiar.addEventListener("click", ()=>{
    navigator.clipboard.writeText(campoSenha.value);

    botaoCopiar.textContent = "📜 Copiado";

    setTimeout(()=>{
        botaoCopiar.textContent = "📜 Copiar";
    },1500);
});

function aumentar(){
    if(tamanhoSenha < 30){
        tamanhoSenha++;
    }
    numeroSenha.textContent = tamanhoSenha;
    gerarSenha();
}

function diminuir(){
    if(tamanhoSenha > 4){
        tamanhoSenha--;
    }
    numeroSenha.textContent = tamanhoSenha;
    gerarSenha();
}

function gerarSenha(){

    let runas = "";

    if(checkboxes[0].checked) runas += maiusculas;
    if(checkboxes[1].checked) runas += minusculas;
    if(checkboxes[2].checked) runas += numeros;
    if(checkboxes[3].checked) runas += simbolos;

    if(runas === ""){
        campoSenha.value = "";
        atualizarForca(0);
        textoEntropia.textContent = "";
        return;
    }

    let senha = "";

    for(let i=0;i<tamanhoSenha;i++){
        const index = Math.floor(Math.random() * runas.length);
        senha += runas[index];
    }

    campoSenha.value = senha;

    analisarSenha();
}

function analisarSenha(){

    const senha = campoSenha.value;

    tamanhoSenha = senha.length;
    numeroSenha.textContent = tamanhoSenha;

    let poder = 0;

    if(/[A-Z]/.test(senha)) poder += 26;
    if(/[a-z]/.test(senha)) poder += 26;
    if(/[0-9]/.test(senha)) poder += 10;
    if(/[!@#$%&*?]/.test(senha)) poder += 8;

    if(senha.length === 0){
        atualizarForca(0);
        textoEntropia.textContent = "";
        return;
    }

    const entropia = senha.length * Math.log2(poder || 1);

    textoEntropia.textContent =
        "⚜ Poder Arcano: " + entropia.toFixed(1) + " bits";

    atualizarForca(entropia);
}

function atualizarForca(entropia){

    barraForca.classList.remove("fraca","media","forte");

    if(entropia < 40){
        barraForca.classList.add("fraca");
    }
    else if(entropia < 60){
        barraForca.classList.add("media");
    }
    else{
        barraForca.classList.add("forte");
    }
}

// inicia forja
gerarSenha();const campoSenha = document.querySelector("#campo-senha");
const numeroSenha = document.querySelector(".parametro-senha__texto");
const botoes = document.querySelectorAll(".parametro-senha__botao");
const checkboxes = document.querySelectorAll(".checkbox");
const barraForca = document.querySelector(".forca");
const textoEntropia = document.querySelector(".entropia");

const botaoGerar = document.querySelector("#gerar");
const botaoCopiar = document.querySelector("#copiar");

let tamanhoSenha = 12;
numeroSenha.textContent = tamanhoSenha;

// Runas (caracteres)
const maiusculas = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const minusculas = "abcdefghijklmnopqrstuvwxyz";
const numeros = "0123456789";
const simbolos = "!@#$%&*?";

botoes[0].addEventListener("click", diminuir);
botoes[1].addEventListener("click", aumentar);

checkboxes.forEach(cb=>{
    cb.addEventListener("change", gerarSenha);
});

campoSenha.addEventListener("input", analisarSenha);

botaoGerar.addEventListener("click", gerarSenha);

botaoCopiar.addEventListener("click", ()=>{
    navigator.clipboard.writeText(campoSenha.value);

    botaoCopiar.textContent = "📜 Copiado";

    setTimeout(()=>{
        botaoCopiar.textContent = "📜 Copiar";
    },1500);
});

function aumentar(){
    if(tamanhoSenha < 30){
        tamanhoSenha++;
    }
    numeroSenha.textContent = tamanhoSenha;
    gerarSenha();
}

function diminuir(){
    if(tamanhoSenha > 4){
        tamanhoSenha--;
    }
    numeroSenha.textContent = tamanhoSenha;
    gerarSenha();
}

function gerarSenha(){

    let runas = "";

    if(checkboxes[0].checked) runas += maiusculas;
    if(checkboxes[1].checked) runas += minusculas;
    if(checkboxes[2].checked) runas += numeros;
    if(checkboxes[3].checked) runas += simbolos;

    if(runas === ""){
        campoSenha.value = "";
        atualizarForca(0);
        textoEntropia.textContent = "";
        return;
    }

    let senha = "";

    for(let i=0;i<tamanhoSenha;i++){
        const index = Math.floor(Math.random() * runas.length);
        senha += runas[index];
    }

    campoSenha.value = senha;

    analisarSenha();
}

function analisarSenha(){

    const senha = campoSenha.value;

    tamanhoSenha = senha.length;
    numeroSenha.textContent = tamanhoSenha;

    let poder = 0;

    if(/[A-Z]/.test(senha)) poder += 26;
    if(/[a-z]/.test(senha)) poder += 26;
    if(/[0-9]/.test(senha)) poder += 10;
    if(/[!@#$%&*?]/.test(senha)) poder += 8;

    if(senha.length === 0){
        atualizarForca(0);
        textoEntropia.textContent = "";
        return;
    }

    const entropia = senha.length * Math.log2(poder || 1);

    textoEntropia.textContent =
        "⚜ Poder Arcano: " + entropia.toFixed(1) + " bits";

    atualizarForca(entropia);
}

function atualizarForca(entropia){

    barraForca.classList.remove("fraca","media","forte");

    if(entropia < 40){
        barraForca.classList.add("fraca");
    }
    else if(entropia < 60){
        barraForca.classList.add("media");
    }
    else{
        barraForca.classList.add("forte");
    }
}

// inicia forja
gerarSenha();const campoSenha = document.querySelector("#campo-senha");
const numeroSenha = document.querySelector(".parametro-senha__texto");
const botoes = document.querySelectorAll(".parametro-senha__botao");
const checkboxes = document.querySelectorAll(".checkbox");
const barraForca = document.querySelector(".forca");
const textoEntropia = document.querySelector(".entropia");

const botaoGerar = document.querySelector("#gerar");
const botaoCopiar = document.querySelector("#copiar");

let tamanhoSenha = 12;
numeroSenha.textContent = tamanhoSenha;

// Runas (caracteres)
const maiusculas = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
const minusculas = "abcdefghijklmnopqrstuvwxyz";
const numeros = "0123456789";
const simbolos = "!@#$%&*?";

botoes[0].addEventListener("click", diminuir);
botoes[1].addEventListener("click", aumentar);

checkboxes.forEach(cb=>{
    cb.addEventListener("change", gerarSenha);
});

campoSenha.addEventListener("input", analisarSenha);

botaoGerar.addEventListener("click", gerarSenha);

botaoCopiar.addEventListener("click", ()=>{
    navigator.clipboard.writeText(campoSenha.value);

    botaoCopiar.textContent = "📜 Copiado";

    setTimeout(()=>{
        botaoCopiar.textContent = "📜 Copiar";
    },1500);
});

function aumentar(){
    if(tamanhoSenha < 30){
        tamanhoSenha++;
    }
    numeroSenha.textContent = tamanhoSenha;
    gerarSenha();
}

function diminuir(){
    if(tamanhoSenha > 4){
        tamanhoSenha--;
    }
    numeroSenha.textContent = tamanhoSenha;
    gerarSenha();
}

function gerarSenha(){

    let runas = "";

    if(checkboxes[0].checked) runas += maiusculas;
    if(checkboxes[1].checked) runas += minusculas;
    if(checkboxes[2].checked) runas += numeros;
    if(checkboxes[3].checked) runas += simbolos;

    if(runas === ""){
        campoSenha.value = "";
        atualizarForca(0);
        textoEntropia.textContent = "";
        return;
    }

    let senha = "";

    for(let i=0;i<tamanhoSenha;i++){
        const index = Math.floor(Math.random() * runas.length);
        senha += runas[index];
    }

    campoSenha.value = senha;

    analisarSenha();
}

function analisarSenha(){

    const senha = campoSenha.value;

    tamanhoSenha = senha.length;
    numeroSenha.textContent = tamanhoSenha;

    let poder = 0;

    if(/[A-Z]/.test(senha)) poder += 26;
    if(/[a-z]/.test(senha)) poder += 26;
    if(/[0-9]/.test(senha)) poder += 10;
    if(/[!@#$%&*?]/.test(senha)) poder += 8;

    if(senha.length === 0){
        atualizarForca(0);
        textoEntropia.textContent = "";
        return;
    }

    const entropia = senha.length * Math.log2(poder || 1);

    textoEntropia.textContent =
        "⚜ Poder Arcano: " + entropia.toFixed(1) + " bits";

    atualizarForca(entropia);
}

function atualizarForca(entropia){

    barraForca.classList.remove("fraca","media","forte");

    if(entropia < 40){
        barraForca.classList.add("fraca");
    }
    else if(entropia < 60){
        barraForca.classList.add("media");
    }
    else{
        barraForca.classList.add("forte");
    }
}

// inicia forja
gerarSenha();

