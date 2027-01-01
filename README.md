# Kuro Sushi Lab — App de pedidos

Web app de pedidos para restaurante japonês, com destaque para o monte-seu-combo.

> Prévia de app de pedidos montada para apresentação à Kuro Sushi Lab (Bairro Modelo, modelo demo). A loja ainda não adotou esta página.

## Stack
HTML, CSS e JavaScript puro em página única, mobile-first, sem backend.

## Funcionalidades
- Cardápio navegável por categorias com fotos
- Carrinho com quantidades, observações e total em tempo real
- Monte seu combo com peças selecionáveis
- Finalização do pedido formatada para o WhatsApp da loja

## Como rodar
Sirva a pasta com qualquer servidor estático (`npx serve .`) ou abra o `index.html`.

## Imagens
A pasta `imagens/` contém as 34 fotos utilizadas no aplicativo. O arquivo `mapeamento-imagens.json` liga cada item do cardápio (41 itens com imagem) à foto exata em `imagens/`; o `index.html` já aponta cada item para a respectiva imagem.
