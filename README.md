# SNOOPY OBB — distribuição pública

## Versão 1.1.4 (build 14)

A [release v1.1.4-build14](https://github.com/guimodtv/snoopy-obb-updates/releases/tag/v1.1.4-build14) contém a IPA unsigned e os pacotes `.3105` atualmente disponíveis para as Funções 1–3.

O app consulta `config.json` ao abrir e usa a configuração online para controlar quais funções aparecem no painel e os nomes exibidos. A configuração inicial mostra as Funções 1–4; as Funções 5–20 começam ocultas. Uma função aplicada localmente permanece visível até ser restaurada, mesmo que seja ocultada online, para não impedir a restauração.

A Função 1 aparece como **HS PEITO ANTENA**. As Funções 2 e 3 aparecem como **Holograma Arma** e **Holograma Personagem**. A Função 4 aparece no painel, mas ainda não tem pacote `.3105`; ela só poderá baixar/aplicar um pacote quando esse arquivo for publicado no endereço configurado. Os slots 5–20 já têm URLs estáveis preparados e podem ser preenchidos sem gerar outra IPA.

## Pacotes e aplicação

Os pacotes disponíveis são `HSPEITOSNOOPYOBB.3105` (Função 1), `HOLOGRAMAARMA.3105` (Função 2) e `HOLOGRAMAPERSONAGEM.3105` (Função 3). O app baixa/importa os arquivos quando necessário; o switch local aplica o pacote e, ao desligar, restaura os arquivos originais. A configuração online controla visibilidade e rótulos; não substitui o switch local de aplicar/restaurar.

Para adicionar um pacote a um slot preparado, publique o arquivo usando o nome de asset configurado para aquela função em uma nova release pública e mantenha a respectiva URL em `config.json`. Para esconder/mostrar uma função, altere `functions.functionN`; para renomeá-la, altere `function_display_names.functionN`.

## Instalação

A IPA distribuída é unsigned, sem assinatura nem perfil de provisionamento. Ela precisa ser assinada/instalada por um método de sideload compatível com o aparelho; o app não instala a IPA por conta própria. A tela de acesso solicita a chave **SNOOPY OBB** em cada sessão/retorno ao primeiro plano.

Não publique certificados ou credenciais privadas neste repositório.
