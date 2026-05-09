# Manipulação de listas em JavaScript utilizando: map, filter e reducer.

De começo vamos criar uma array (lista) para se ter como base:
```javascript
const produtos = [
  { id: 1, nome: 'Hambúrguer Clássico', preco: 25.00, categoria: 'Lanches' },
  { id: 2, nome: 'Batata Frita', preco: 15.00, categoria: 'Acompanhamentos' },
  { id: 3, nome: 'Refrigerante Cola', preco: 8.00, categoria: 'Bebidas' },
  { id: 4, nome: 'Pizza Margherita', preco: 45.00, categoria: 'Pratos Principais' },
  { id: 5, nome: 'Suco de Laranja', preco: 12.00, categoria: 'Bebidas' }
]; 
```
## 1. Função Map
O map ele percorre o array original e cria um novo array com o **mesmo tamanho do original**, mas com os dados transformados pela função que você passar.

```javascript
// extrair apenas o nome
const nomesDosProdutos = produtos.map((produto) => {
  return produto.nome;
}); 
console.log(nomesDosProdutos);
```
O argumento (elemento atual) é obrigatório para que a função funcione, o próximo argumento seria o índice (opcional).
Exemplo:
```javascript
const listaComIndex = produtos.map((produto, index) => `Produto ${index}: ${produto.nome}`);
console.log(listaComIndex);
```
## 2. Função Filter
O filter ele cria um novo array **apenas** com os elementos que passarem em uma verificação/filtragem (ou seja, quando a função de callback retornar true). **Seu tamanho pode ser menor ou igual ao original**

```javascript
// pegar apenas bebidas
const apenasBebidas = produtos.filter((produto) => {
  return produto.categoria === 'Bebidas';
});
console.log(apenasBebidas);
```
O argumento (elemento atual) é obrigatório para que a função funcione, o próximo argumento seria o índice (opcional).
```javascript
const bebidasIndexPar = produtos.filter((produto, index) => {
  return produto.categoria === 'Bebidas' && index % 2 === 0;
});

console.log(bebidasIndexPar);
```
## 3. Função Reduce
O reduce ele vai retornar um único valor (que pode ser um número, uma string, um objeto ou até outro array).
Recebe dois parâmetros na função callback: o acumulador (o total até o momento) e o item atual. É recomendado passar um valor inicial como segundo parâmetro do método.

```javascript
// somar os preços do carrinho
// 0 é o valor inicial do 'total'
const valorTotal = produtos.reduce((total, produtoAtual) => {
  return total + produtoAtual.preco;
}, 0);

console.log(`Valor Total: R$ ${valorTotal.toFixed(2)}`);
```
Sua função callback pode conter 4 argumentos, acumulador (acc): O valor retornado na última iteração (o resultado acumulado até agora), valorAtual (cur): O elemento atual que está sendo processado no array, index (opcional): O índice do elemento atual e o array (opcional): O array original que o reduce está percorrendo.
**O valor inicial é informado após a função callback, como o segundo argumento da função/método. Pode ser iniciada com: 0, [], ou {}.**

## Utilizando tudo ao mesmo tempo
Desconto de 10% nas bebidas, informando o valor total apenas das bebidas após o desconto.
```javascript
const totalBebidasDesconto = produtos
  .filter(produto => produto.categoria === 'Bebidas') // filtra para apenas bebidas
  .map(bebida => bebida.preco * 0.90)                 // modifica para aplicar o desconto
  .reduce((total, preco) => total + preco, 0);        // faz o cálculo do preço final (reduzindo a um único valor)

console.log(totalBebidasDesconto.toFixed(2));
```


