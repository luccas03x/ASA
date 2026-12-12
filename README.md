<h1 align="center">ASA</h1>
<p align="center"><i>Automatic Security Access</i></p>

<p align="center">
  <img src="img/BANNER.png" alt="Banner da ASA" width="100%">
</p>

<p align="center">
  <a href="https://luccas03x.github.io/ASA/"><b>🔗 Ver o site no ar</b></a>
</p>

---

## 📌 Sobre o projeto

A **ASA** (*Automatic Security Access*, ou Acesso Seguro Automático) é uma empresa fictícia de automação residencial. Ela foi criada como projeto do **Técnico em Informática** (Educandário Santa Rita de Cássia, 2019) por uma equipe de dez alunos do 1º, 2º e 3º ano do Ensino Médio, organizada como uma empresa de verdade: coordenador, gerentes e funcionários.

O produto da empresa é o **BlueAccess**, um sistema que abre o portão automático de casas e condomínios pelo celular, via Bluetooth. Os diferenciais pensados para ele eram:

- **Aplicativo** com botões de abrir e fechar o portão e o status dele (aberto ou fechado) em tempo real
- **Câmera** na frente da casa, que o cliente acessa pelo próprio app
- **Cartão magnético** (RFID) para pedestres ou para quando o celular está sem bateria

O projeto teve três entregas: o aplicativo, uma **maquete do portão com Arduino** e este **site comercial**, que divulga o produto em cinco páginas:

- Início: quem somos e organograma da equipe
- Produto: o BlueAccess, o cartão magnético e a câmera
- Aplicativo: as funções da tela do app
- Manual de Instruções: funcionamento, peças e precauções, com o [manual em PDF](Manual%20de%20Instru%C3%A7%C3%A3o%20-%20ASA.pdf) para download
- Mídias Sociais: como a empresa usaria o Instagram e o Facebook

## 🚀 Meu primeiro site

O site da ASA foi o **primeiro site que eu fiz na vida**, e ele foi feito **totalmente do zero**: sem template pronto e sem copiar layout de ninguém. Cada página, o menu, os cards e o rodapé foram montados por mim, aprendendo enquanto fazia.

No começo, o site foi feito em **PHP**. Depois eu converti tudo para **HTML**, que era o que o projeto realmente precisava, já que as páginas não tinham nenhuma parte dinâmica. A pasta `php/` guarda essa primeira versão, do jeito que ela era.

> ⚠️ **Projeto de 2019, mantido como registro.** O código foi preservado como estava na entrega, com todos os erros de iniciante, justamente para mostrar o ponto de partida da minha evolução.

## 🛠️ Tecnologias

- HTML5 e CSS3
- [Bootstrap 4](https://getbootstrap.com/docs/4.3/) (grid, cards e botões)
- Font Awesome (ícones)
- Arduino na maquete: servo-motor, módulo Bluetooth, leitor RFID, buzzer e LEDs

A primeira versão do site foi feita em PHP (pasta `php/`) e depois convertida para HTML, que é a versão publicada.

## 👤 Minha participação

Eu era o **Desenvolvedor de Aplicativo** da equipe e também fiz o site:

- Criação do site do zero, primeiro em PHP e depois convertido para HTML
- Desenvolvimento do aplicativo **BlueAccess**, com a conexão Bluetooth e os botões de abrir e fechar o portão
- Integração do app com a maquete do portão feita em Arduino
- Status do portão e acesso à câmera dentro do aplicativo

## 💭 O que eu faria diferente hoje

Olhando para este código alguns anos depois, eu mudaria:

- **Erros básicos de HTML:** a página declara `charset="UTF-g"` (um erro de digitação) e a tag `<meta>` fica fora do `<head>`. Hoje eu começaria pelo esqueleto correto, com `<!DOCTYPE html>` e o `<title>` dentro do `<head>`.
- **Bibliotecas misturadas:** o CSS é do Bootstrap 4, mas o JavaScript carregado é do Bootstrap 3, e o arquivo `assets/css/Footer-with-button-logo.css` nem existe no projeto. Hoje eu usaria CSS moderno (Flexbox/Grid) e só o que o site realmente precisa.
- **Links quebrados:** os links do rodapé apontam para arquivos `.php` que não estão na mesma pasta das páginas `.html`, então eles não funcionam no site publicado.
- **Código repetido:** o cabeçalho e o rodapé estão copiados em todas as páginas, e a versão antiga em `php/` ficou com os acentos quebrados por causa da codificação do arquivo. Hoje eu usaria o PHP justamente para isso: um único arquivo para o cabeçalho e o rodapé, chamado com `include` em todas as páginas.
- **Responsividade:** o banner tem largura fixa de 1350px e estoura em telas pequenas. Hoje eu pensaria primeiro no celular (*mobile-first*), ainda mais num produto que é um aplicativo.
- **HTML semântico e acessível:** trocar `<font>` e `<center>` por CSS, usar `<header>`, `<nav>` e `<main>`, e colocar `alt` em todas as imagens.
- **Organização dos arquivos:** nomes sem espaços e sem acento, remoção de imagens que não são usadas e imagens otimizadas.

## 👥 Equipe

| Integrante | Função |
|---|---|
| Matheus Noronha | Coordenador |
| Larissa Vasconcelos | Gerente de Desenvolvimento Gráfico |
| Luccas Alberto | Desenvolvedor de Aplicativo |
| Gabriela Monden | Gerente de Divulgação |
| Lucas | Desenvolvedor |
| Vinícius | Desenvolvedor |
| Marcelo | Produtor Digital |
| Gabriel | Desenvolvedor |
| Victoria | Desenvolvedora |
| Deboráh | Analista de Mídias |

## 📱 Redes sociais do projeto

[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/empresa_asa/)
[![Facebook](https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/profile.php?id=100069575013947&locale=pt_BR)
