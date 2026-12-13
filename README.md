# Rota de Socorro — protótipo

Protótipo de app para socorro de vítimas em operação policial: hospital mais próximo por especialidade,
rota no Google Maps/Waze, ficha de heliponto, ligação para CEPOLC/hospital e anamnese rápida com envio
por WhatsApp/e-mail.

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
- Heliponto Mater Dei (SSQH): https://ourairports.com/airports/SSQH/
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
