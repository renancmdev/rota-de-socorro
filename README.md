# Rota de Socorro — protótipo

Protótipo de app para socorro de vítimas em operação policial: hospital mais próximo por especialidade,
rota no Google Maps/Waze, ficha de heliponto, ligação para CEPOLC/hospital e anamnese rápida com envio
por WhatsApp/e-mail.

## Recursos

- Alerta vermelho quando não há GPS (o app nunca inventa uma posição) e aviso de posição antiga/imprecisa
- Alerta rápido à CEPOLC: 4 perguntas por toque, sem digitar; os dados seguem para a ficha completa, enviada depois como complemento
- Dados do policial e nomes da equipe salvos só no aparelho; um toque em "Quem está ferido?" preenche a identificação
- Botão "Cheguei": avisa a CEPOLC da chegada, com hospital, horário e tempo desde o alerta
- Aviso à chefia e à equipe (cadastradas em lote, só no aparelho): SMS para todos, grupo do WhatsApp ou um a um, sem dados clínicos
- Ficha de anamnese salva a cada toque (sobrevive a recarregar a página ao trocar de app)
- Funciona sem internet e pode ser instalado na tela inicial (service worker + manifest)
- Alerta de torniquete em 60 e 120 min, com vibração, visível em todas as telas
- Mensagem para aeronave: posição da equipe e heliponto de destino em graus/minutos/segundos
- Tempo pelas ruas opcional (OSRM público; desligado por padrão porque envia a posição a servidor externo)
- Situação do hospital (Lotado / Porta fechada) marcada no aparelho, expira em 6 h; o SOS ignora "porta fechada"
- PIN para a tela Config e registro de uso (só metadados)

## Base de hospitais — Belo Horizonte, Contagem e Betim

29 hospitais (22 de BH, 4 de Contagem e 3 de Betim), a partir de uma lista recebida em 27/12/2026 e conferida
com fontes públicas. **Não usar em ocorrência real antes de confirmar os itens marcados "a confirmar" no app.**

Regras:
- O **SOS** só indica hospitais com `Trauma/Politrauma`: João XXIII, Risoleta Neves, Odilon Behrens,
  Municipal de Contagem e Regional de Betim. Os demais aparecem na lista, com o tipo de acesso
  (SUS, regulado, convênio, IPSM, Unimed).
- Onde a lista e a fonte oficial divergem, vale a fonte oficial; o número recebido fica em "a confirmar".
- Ao mudar a base, altere `DB_VER` no `index.html`; sem isso os aparelhos continuam com a base antiga.

Fontes:
- Coordenadas: OpenStreetMap. A do Hospital Santa Helena é a da rua, não a do prédio.
- Helipontos: AISWEB/DECEA, consultado em 27/12/2026 (SDHM, SSQH, SDYM, SSAA, SSGK, SWUG, SJHY).
  Coordenadas dos pontos de pouso: OurAirports.
- Heliponto do João XXIII (antigo SIRK/MG0233): excluído do cadastro pela Portaria ANAC 9.414/SIA, de 04/10/2022:
  https://www.anac.gov.br/assuntos/legislacao/legislacao-1/portarias/2022/portaria-9414
- Heliponto do Risoleta Neves: sem código de registro; consta como fechado no OurAirports.
- Telefones conferidos: https://portalbelohorizonte.com.br/informacoes-uteis/pronto-socorro-hospitais ,
  https://prefeitura.pbh.gov.br/saude/informacoes/atencao-a-saude/rede-hospitalar , https://wp.hmdcc.com.br/ ,
  https://portal.contagem.mg.gov.br/ , https://www.mg.gov.br/ e sites dos hospitais.
- Telefones sem confirmação em fonte oficial: marcados em "a confirmar" em cada hospital.
