# Regras Funcionais, Não Funcionais e de Negócio

### RF

1. Permitir cadastro do usuário com número de telefone e senha.
2. Permitir login do usuário pelo número de telefone e senha.
3. Permitir que um usuário crie uma família e convide outros membros para participar dela.
4. Permitir que qualquer membro da família adicione, edite ou remova itens da lista de compras do dia.
5. Permitir que o usuário marque um item como "Outra Opção", vinculando um produto alternativo previamente cadastrado ao item original.
6. Permitir que o usuário visualize quantos itens já foram colocados no carrinho em relação ao total da lista (ex: "8 de 15 itens").

### RNF (Requisitos Não Funcionais)

1. As atualizações feitas por um membro da família (marcar item, mover entre carrinho, etc.) devem ser refletidas nos dispositivos dos demais membros em até 3 segundos.
2. O sistema deve continuar funcionando (leitura e edição local) mesmo sem conexão com a internet, sincronizando as alterações assim que a conexão for restabelecida.
3. O aplicativo deve funcionar em dispositivos Android.
4. A senha do usuário deve ser armazenada de forma criptografada, nunca em texto puro, tanto em trânsito quanto em repouso no banco de dados.

### RN (Regras de Negócio)

1. Um número de telefone só pode estar vinculado a uma única família por vez.
2. Um item só pode existir em um dos dois estados (Fora do Carrinho ou Dentro do Carrinho) simultaneamente — nunca nos dois ao mesmo tempo.
3. Apenas o membro da família que criou a lista (ou um "administrador" da família) pode excluir a lista inteira; os demais membros podem apenas editar itens.