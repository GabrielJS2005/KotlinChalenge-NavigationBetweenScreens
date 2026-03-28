1º Commit

MainActivity:

Anteriormente, a rota para o perfil era estática:

Kotlin



composable(route = "perfil") {

    PerfilScreen(modifier = Modifier.padding(innerPadding), navController)

}



A rota "perfil" não aceitava qualquer informação extra.

O componente PerfilScreen era chamado apenas com o modificador de layout e o controlador de navegação.

Provavelmente, mostrava sempre os mesmos dados ou dependia de algum estado global.

As alterações introduziram a passagem de parâmetros dinâmicos através da URL da rota:

Kotlin



composable(route = "perfil/{nome}")



O trecho {nome} é um argumento variável. Isto significa que a aplicação agora pode navegar para perfil/Gabriel, perfil/Ana, etc.

Kotlin



val nome: String? = it.arguments?.getString("nome", "Usuário Genérico")





it refere-se à NavBackStackEntry, que contém as informações da navegação atual.

O código tenta recuperar o valor associado à chave "nome".

Caso o valor não seja encontrado, foi definido um valor padrão: "Usuário Genérico".

Kotlin



PerfilScreen(modifier = Modifier.padding(innerPadding), navController, nome!!)



Agora, o componente PerfilScreen recebe uma nova variável: nome.

O operador !! (not-null assertion) é usado para garantir que o valor não é nulo ao ser passado para o ecrã, baseando-se no valor padrão definido na linha anterior.

Menu Screen:



Como era antes:

Kotlin



onClick = { navController.navigate("perfil") },



Chamava o navController para navegar para a rota "perfil".

Como vimos no ficheiro anterior, esta era uma rota estática.

Não passava nenhuma informação sobre quem era o utilizador. O destino (PerfilScreen) não tinha contexto sobre qual perfil carregar.



Após as alterações:

Kotlin



onClick = { navController.navigate("perfil/Fulano de Tal") },



Agora a navegação utiliza uma URL dinâmica.

O valor "Fulano de Tal" foi anexado à rota após a barra ( / ).

Este valor preenche o parâmetro {nome} que foi definido na MainActivity.

Quando o utilizador clica, o sistema de navegação "empacota" o nome "Fulano de Tal" e entrega-o ao ecrã de perfil.

Perfil Screen:



O que foi removido (Linha 20 vermelha): A função aceitava apenas o modifier e o navController.

Ela era "cega" quanto ao conteúdo que deveria exibir.



O que foi acrescentado (Linhas 20-24 verdes):

Kotlin



nome: String





Novo Parâmetro: A função agora exige um argumento do tipo String chamado nome.



Acoplamento Necessário: Isso torna o componente dependente de uma informação externa.

Agora, quem quiser chamar o PerfilScreen precisa dizer de quem é esse perfil.



O que foi removido (Linha 28 vermelha):

Kotlin



text = "PERFIL",



O texto era estático. Independentemente de quem acessasse, o título no ecrã seria sempre apenas "PERFIL".



O que foi acrescentado (Linha 32 verde):

Kotlin



text = "PERFIL - $nome",





Interpolação de String: O símbolo $ no Kotlin é usado para inserir o valor de uma variável diretamente dentro de uma String.



Resultado Visual: Se o valor da variável nome for "Fulano de Tal", o ecrã exibirá: "PERFIL - Fulano de Tal".

2º Commit

1º Mudança:



MainActivity: a principal alteração aqui é a transformação de uma rota estática numa rota que aceita argumentos opcionais.

A rota era apenas "pedidos". Não havia forma de passar informações extras para o ecrã PedidosScreen através da URL de navegação.

A rota mudou para "pedidos?cliente={cliente}". O símbolo ? indica que cliente é um parâmetro de consulta (query parameter) opcional.

Foi adicionada a lista arguments = listOf(navArgument("cliente") { ... }). Isso instrui o sistema de navegação a procurar por esse valor.

Dentro do navArgument, foi definido um defaultValue = "Cliente Genérico". Se ninguém passar um nome ao navegar para esta rota, a aplicação não crasha e usa este nome padrão.

No bloco da função, o valor é extraído com it.arguments?.getString("cliente") e passado diretamente para o construtor do PedidosScreen.

2º Mudança:



PedidoScreen: Foi adicionado um novo parâmetro: cliente: String?.

O símbolo ? indica que este valor pode ser nulo (nullable).

Isto permite que o ecrã receba o nome do cliente vindo da rota de navegação que analisámos anteriormente.

O texto agora utiliza interpolação de strings do Kotlin: "PEDIDOS - $cliente".

O símbolo $ antes de cliente diz ao código para substituir aquele espaço pelo valor real da variável.

Se a variável cliente contiver "Gabriel", o ecrã mostrará: PEDIDOS - Gabriel.

3º Commit:



MenuScreen: onClick = { navController.navigate("pedidos?cliente=Cliente XPTO") }

Aqui foi introduzida a passagem de argumentos opcionais através de uma query string (semelhante ao que se usa em URLs de sites).

Agora, ao navegar para o ecrã de "pedidos", o código envia um parâmetro chamado cliente.

O valor enviado para esse parâmetro é "Cliente XPTO".

O ecrã de destino (pedidos) poderá agora ler este valor e, por exemplo, mostrar apenas as encomendas pertencentes ao "Cliente XPTO" ou exibir o nome do cliente no título da página.

4º Commit

MenuScreen:

No ficheiro do menu, o botão foi atualizado para enviar mais informações.



Antes: Navegava apenas com o nome: "perfil/Fulano de Tal".



Depois: Agora envia também a idade: "perfil/Fulano de Tal/27".



O que mudou: A rota de navegação tornou-se mais complexa para incluir um segundo argumento na URL.

MainActivity:

Este ficheiro é o "cérebro" da navegação, onde defines como a aplicação interpreta as rotas.

Definição da Rota: A rota mudou de perfil/{nome} para perfil/{nome}/{idade}. Isso diz ao Android que ele deve esperar dois valores após o prefixo "perfil".

Tipagem (Arguments): Foi adicionada uma lista de arguments. Note que o sistema agora sabe que nome é uma StringType e idade é obrigatoriamente uma IntType.



Extração de Dados: O código agora utiliza it.arguments?.getInt("idade", 0) para recuperar o valor numérico com segurança, definindo um valor padrão (0) caso algo falhe.

PerfilScreen:

Finalmente, o ecrã que recebe os dados foi atualizado para os utilizar.



Parâmetros da Função: A função PerfilScreen agora aceita um novo parâmetro: idade: Int.



Interface (UI): O componente Text foi alterado de "PERFIL - $nome" para "PERFIL - $nome tem $idade anos".



Resultado: A interface agora reflete todos os dados que foram passados desde o primeiro clique no menu. 