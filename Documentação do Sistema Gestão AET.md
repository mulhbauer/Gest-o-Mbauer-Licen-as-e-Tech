# Documentação do Sistema Gestão AET

18 de dez. de 2026 · @Juliano

## Visão geral

O Gestão AET é um sistema web de arquivo único (`gestao-aet.html`) para cadastrar transportadoras, suas frotas e as composições de veículos usadas em transporte especial (AET). Funciona offline, sem instalação e sem servidor.

## Como usar

O sistema abre com dois cliques no arquivo, em qualquer navegador moderno (Chrome, Edge ou Firefox).

1. Salve o arquivo em uma pasta e abra-o no navegador.
2. Use sempre o mesmo navegador e o mesmo arquivo, porque os dados ficam guardados no navegador.
3. Troque o tema (Padrão, White ou Dark) no seletor do topo. A escolha fica salva.

## Navegação

A navegação combina menu lateral, botão Voltar e busca global.

- **Menu lateral:** lista Clientes e, ao abrir um cliente, as seções Dados Gerais, Documentos, Frota e Composições, com contagens e atalhos de ação.
- **Botão Voltar (topo):** retorna à tela ou aba anterior.
- **Busca (topo):** filtra clientes por CNPJ, razão social, nome fantasia ou placa.
- **Tecla Esc:** fecha a janela aberta.

## Módulos

O sistema tem quatro módulos, todos dentro do perfil do cliente.

### Clientes

- Campos: CNPJ, razão social, nome fantasia, endereço completo, telefone/WhatsApp e e-mail.
- O CNPJ é validado pelos dígitos verificadores, e o sistema impede CNPJs duplicados.
- O CEP preenche o endereço automaticamente quando há internet (serviço ViaCEP).
- O telefone gera um botão que abre a conversa no WhatsApp.
- Excluir um cliente apaga também seus documentos, veículos e composições.

### Documentos

- Envio de vários arquivos de uma vez, com categoria: Contrato, Procuração, CRLV, Cartão CNPJ, RNTRC, Licença/AET ou Outro.
- Cada arquivo guarda nome, categoria, data de envio, tamanho e caminho interno.
- É possível visualizar, baixar e excluir.

### Frota

- Três tipos de veículo: Caminhão, Cavalinho Mecânico e Carreta Prancha.
- O formulário muda conforme o tipo, com os campos definidos no escopo original.
- A quantidade de eixos gera as linhas da tabela de eixos (nº de pneus e distância).
- Os conjuntos de eixos têm número, tipo (I, D, T ou M), tandem e peso.

### Composições

Uma composição combina um trator, um 1º reboque e, opcionalmente, um 2º reboque do mesmo cliente. Os cálculos são automáticos e ficam salvos com a composição:

| Item | Cálculo |
| --- | --- |
| (a) Somatória das distâncias entre eixos | Soma das distâncias dos eixos dos veículos selecionados |
| (f) Comprimento total do conjunto | a + b + c + d + e |
| Tara total | Soma das taras dos veículos |
| PBTC | Tara total + carga + pescoço hidráulico + contrapesos |

O botão **Ficha / Imprimir** gera a tabela padronizada do conjunto, que pode ser impressa ou salva em PDF pelo navegador.

## Armazenamento

Os dados ficam no IndexedDB do navegador, no banco `aet_db`, com quatro tabelas:

| Tabela | Conteúdo |
| --- | --- |
| `clientes` | Dados cadastrais das transportadoras |
| `documentos` | Metadados e o arquivo em si |
| `veiculos` | Dados do veículo, com eixos e conjuntos embutidos |
| `composicoes` | Conjuntos transportadores com medidas, pesos e cálculos |

O botão **Esquema SQL** mostra o modelo relacional equivalente (PostgreSQL), para uma futura migração.

## Limitações e cuidados

O principal risco é perder os dados: limpar os dados do site ou trocar de navegador ou computador apaga o cadastro, e ainda não existe backup em arquivo.

- Não há login, e o sistema não suporta vários usuários ao mesmo tempo.
- A soma (a) usa todas as distâncias informadas nos eixos. Deixe a distância do 1º eixo em branco ou zero se ela não deve entrar no cálculo.
- A busca automática de CEP exige internet. O restante funciona offline.
