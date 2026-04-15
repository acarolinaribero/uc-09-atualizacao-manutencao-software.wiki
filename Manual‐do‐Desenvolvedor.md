## Botão WhatsApp

O botão flutuante do WhatsApp foi implementado para permitir contato rápido com o cliente.

## Configuração

O link utilizado segue o padrão da API do WhatsApp: https://wa.me/(48) 0000-0000

## Exemplo utilizado no projeto 

https://wa.me/5527997904554

55 → código do Brasil

27 → DDD

restante → número do telefone

## Como alterar o número
* Localize o botão no código HTML
* Encontre o atributo href
* Substitua pelo novo número no mesmo formato

## Galeria de Fotos

A galeria foi criada para exibir imagens dos pets atendidos.

## Como adicionar uma nova foto

Adicione a imagem na pasta do projeto (ex: /assets/img/)

No HTML da galeria, insira um novo elemento:
<img src="assets/img/nome-da-imagem.jpg" alt="Descrição do pet">

## Boas práticas

* Use imagens otimizadas (leve, boa qualidade)
* Nomeie arquivos de forma organizada (ex: pet-banho-01.jpg)
* Sempre preencha o alt para acessibilidade

##  Estilos (Design System)
## # Cores oficiais

* Cor primária: #FF69B4
* Cor secundária: #FFC0CB
* Cor de destaque: #25D366 (WhatsApp)

##  Tipografia
* Fonte principal: Poppins
* Fonte secundária: Arial, sans-serif

 ##  Como alterar estilos
* Acesse o arquivo CSS principal
* Localize as variáveis ou classes de estilo
* Atualize cores ou fontes conforme necessário

##  Observações Gerais
* Manter padrão visual consistente em todas as páginas
* Garantir responsividade em dispositivos móveis
* Priorizar acessibilidade (contraste, alt em imagens, etc.)