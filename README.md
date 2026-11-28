# Controle WK

Fluxo de caixa mensal da WK: recebimentos e gastos separados nos mesmos blocos da planilha
(Cristina Santos Paes · Outros prestadores e fornecedores · Impostos e governo ·
Operacionais / combustível / manutenção), com resultado do mês, acumulado do ano,
gráfico de 12 meses e rankings.

- **Site:** GitHub Pages (este repositório). Não guarda nenhum dado.
- **Dados:** planilha "Controle WK - App (banco de dados)" no Google Drive, acessada por um
  Google Apps Script protegido por senha (menu **Controle WK → Definir senha do site** na planilha).

Instalação do script: Extensões → Apps Script → colar [`apps-script/Code.gs`](apps-script/Code.gs) →
salvar → menu Controle WK → Definir senha → Implantar → Nova implantação → App da Web
(Executar como: Eu · Acesso: Qualquer pessoa) → copiar o endereço `/exec` para [`config.js`](config.js).
**A senha nunca vai no repositório.**
