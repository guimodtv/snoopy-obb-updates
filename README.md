# SNOOPY OBB — distribuição pública

## Versão 1.1.4 (build 16)

A [release v1.1.4-build16](https://github.com/guimodtv/snoopy-obb-updates/releases/tag/v1.1.4-build16) contém a IPA unsigned e os pacotes `.3105` disponíveis para as Funções 1–3.

O app consulta `config.json` ao abrir, ao voltar ao primeiro plano e periodicamente enquanto estiver aberto (intervalo aproximado de 5 segundos). A consulta de visibilidade não espera os pré-downloads dos pacotes terminarem; cada requisição usa um identificador anti-cache. No teste atual, as Funções 1–3 estão visíveis, a Função 4 está oculta e as Funções 5–20 permanecem ocultas. Uma função que ainda esteja aplicada localmente permanece visível até ser restaurada, para não impedir a restauração.

A Função 1 aparece como **HS PEITO ANTENA**. As Funções 2 e 3 aparecem como **Holograma Arma** e **Holograma Personagem**. Os slots 4–20 têm URLs preparadas; a Função 4 ainda não tem pacote `.3105`. As linhas das funções exibem o nome e o switch, sem mensagens de status ou instruções abaixo do nome.

## Pacotes e aplicação

Os pacotes disponíveis são `HSPEITOSNOOPYOBB.3105` (Função 1), `HOLOGRAMAARMA.3105` (Função 2) e `HOLOGRAMAPERSONAGEM.3105` (Função 3). O app baixa/importa os arquivos quando necessário; o switch local aplica o pacote e, ao desligar, restaura os arquivos originais. A configuração online controla visibilidade e rótulos; não substitui o switch local de aplicar/restaurar.

Para adicionar um pacote a um slot preparado, publique o arquivo usando o nome de asset configurado para aquela função em uma nova release pública e mantenha a respectiva URL em `config.json`. Para esconder/mostrar uma função, altere `functions.functionN`; para renomeá-la, altere `function_display_names.functionN`.

## Instalação e acesso

A IPA distribuída é unsigned, sem assinatura nem perfil de provisionamento. Ela precisa ser assinada/instalada por um método de sideload compatível com o aparelho; o app não instala a IPA por conta própria. A chave **SNOOPY OBB** é solicitada uma vez por instalação e a autorização fica registrada localmente até os dados do app serem apagados/desinstalados. Essa trava é local, não uma autenticação remota forte.

Não publique certificados ou credenciais privadas neste repositório.
