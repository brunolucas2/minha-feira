## Minha Feira

Sistema feito para facilitar o dia a dia de famílias, facilitando a comunicação entre os membros, com a finalidade de tornar o processo de ir ao mercado mais leve e organizado.

### Escopo atual (MVP)

- O sistema será **multiusuário**, com sincronização em tempo real entre os membros da família.
- **Stack definida:** Supabase (banco de dados relacional + autenticação + sincronização em tempo real).
- Por enquanto, cada família terá **apenas uma lista ativa**, referente ao dia atual — sem seleção de dias da semana.

**Roadmap futuro (fora do escopo atual):** permitir criar listas vinculadas a dias específicos da semana (segunda a sexta), com a opção do dia sumindo da seleção assim que ele passar. Essa evolução será feita depois que a lógica principal (fora/dentro do carrinho + sincronização multiusuário) estiver validada e funcionando.

### Descrição textual das telas

1 - Tela de login, com número de telefone e senha.

2 - **Tela principal**, essa tela é onde fica a listagem da feira do dia.

Com duas sub-telas:

- **Fora do Carrinho**: são os itens que ainda não foram colocados dentro do carrinho.
- **Dentro do Carrinho**: são os itens que já foram colocados no carrinho.

**Obs:** Ambas as telas terão como formato da lista uma tabela.

Formato: será em formato planilha contendo:

- Tipo
- Nome
- Marca
- Quantidade ou Peso (será escolhido na hora de fazer a lista)

#### Tela - Fora do Carrinho

- Cores: bege e laranja

##### Funcionalidades

Ela terá como funcionalidade guardar os itens que estão atualmente fora do carrinho, trazendo ao usuário um mapa no qual ele pode utilizar para navegar pelo mercado sem ter a dor de cabeça de ter que depender de três opções:

1. Levar a lista anotada em um papel.
2. Depender de ligações ou mensagens em aplicativos de mensageria.
3. Ter que lembrar item por item, caso não tenha nenhuma das duas opções acima.

##### Botões

Dois botões aparecerão na tela caso o usuário selecione qualquer item que estiver na listagem.

1. Colocar no Carrinho
2. Outra Opção

**Colocar no Carrinho**: ao ser clicado, colocará o item dentro do carrinho, retirando-o da tela `Fora do Carrinho`.

**Outra Opção**: ao ser clicado, dará outra opção para aquele item, deixando de depender de apenas um item em particular. Exemplo: Azeite extra virgem (Galo). Caso não tenha esse item, ou o usuário queira pegar outro, ele clica no botão e aparece outro no lugar, como: Azeite virgem (Codorna).

**Obs:** o botão `Outra Opção` só será exibido no caso de quem tenha feito a listagem da feira ter colocado outra opção para aquele item.

#### Tela - Dentro do Carrinho

- Cores: bege e vermelho

##### Funcionalidades

Ela terá como funcionalidade guardar os itens que estão atualmente no carrinho, trazendo em mãos o que o usuário colocou dentro do carrinho, tirando a necessidade de olhar o carrinho para ver: o que tem e quanto tem.

Dando ao usuário mais controle sobre o que está dentro do carrinho.

Tendo como botão para acompanhar essa tela:

- **Retirar**: esse botão vai retirar algum item que hoje está no carrinho, fazendo esse item voltar para a tela "Fora do Carrinho".