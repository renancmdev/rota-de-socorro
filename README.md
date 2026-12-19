# Rota de Socorro — protótipo

Protótipo de app para socorro de vítimas em operação policial: hospital mais próximo por especialidade,
rota no Google Maps/Waze, ficha de heliponto, ligação para CEPOLC/hospital e anamnese rápida com envio
por WhatsApp/e-mail.

## Recursos

- Alerta vermelho quando não há GPS (o app nunca inventa uma posição) e aviso de posição antiga/imprecisa
- Alerta rápido à CEPOLC: 4 perguntas por toque, sem digitar; os dados seguem para a ficha completa, enviada depois como complemento
- Dados do policial e nomes da equipe salvos só no aparelho; um toque em "Quem está ferido?" preenche a identificação
- Botão "Cheguei": avisa a CEPOLC da chegada, com hospital, horário e tempo desde o alerta
- Ficha de anamnese salva a cada toque (sobrevive a recarregar a página ao trocar de app)
- Funciona sem internet e pode ser instalado na tela inicial (service worker + manifest)
- Alerta de torniquete em 60 e 120 min, com vibração, visível em todas as telas
- Mensagem para aeronave: posição da equipe e heliponto de destino em graus/minutos/segundos
- Tempo pelas ruas opcional (OSRM público; desligado por padrão porque envia a posição a servidor externo)
- Situação do hospital (Lotado / Porta fechada) marcada no aparelho, expira em 6 h; o SOS ignora "porta fechada"
- PIN para a tela Config e registro de uso (só metadados)

## Base de hospitais — Belo Horizonte/MG

Montada com fontes públicas. **Não usar em ocorrência real antes de confirmar cada item marcado
"a confirmar" no app** (telefone da regulação/sala vermelha, especialidades de plantão, operação noturna
e peso máximo dos helipontos).

Fontes:
- Endereços e telefones: Prefeitura de Belo Horizonte — "Rede hospitalar" (atualizada em 2020):
  https://prefeitura.pbh.gov.br/saude/informacoes/atencao-a-saude/rede-hospitalar
- Odilon Behrens: https://prefeitura.pbh.gov.br/hospital-municipal-odilon-behrens/perguntas-frequentes
- Risoleta (telefone geral 2025): https://www.hrtn.fundep.ufmg.br/
- Heliponto João XXIII (SIRK): https://ourairports.com/airports/SIRK/ e https://aisweb.decea.gov.br/?i=aerodromos&codigo=SIRK
- Heliponto Mater Dei (SSQH): AISWEB/DECEA https://aisweb.decea.mil.br/?i=aerodromos&codigo=SSQH (consultado em 13/12/2026)
- Coordenadas: OpenStreetMap (Nominatim)
- Hospital da Polícia Militar: endereço em https://angels-initiative.com/content/hospital-da-policia-militar-de-minas-gerais ;
  telefone de diretório não oficial (https://www.myhospitalnow.com) — confirmar com a PMMG/IPSM

## Contagem e Betim (fora do app por enquanto — dados em hospitais-contagem-betim.js)

- Hospital Municipal de Contagem: endereço/telefone de diretório (https://www.solutudo.com.br) e Agência Minas — confirmar
- Hospital Público Regional de Betim: endereço e telefone de https://www.myhospitalnow.com — confirmar;
  heliponto SSGK/MG0447: https://ourairports.com/airports/BR-1679/
- Mater Dei Betim-Contagem — heliponto SWUG/MG0295: https://ourairports.com/airports/SWUG/
- Unimed Betim — heliponto SJHY/MG0296: https://ourairports.com/airports/BR-0637/
- Hospital São José e Hospital Santa Rita (Contagem): localização pelo OpenStreetMap; telefone e pronto-socorro não confirmados
