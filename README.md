# meu-bot-navegador

O módulo **Navegador do agente** do [meu-bot](https://agentesgrok.com), num repositório só dele, para entrar no app
pelo link: página **Módulos › Meus módulos › Importar pelo link**.

Com o Navegador do agente na conta, o Navegador aparece na lateral do app e o agente navega por você nele: abre sites,
lê, clica e preenche, sempre pedindo a sua confirmação antes de comprar, pagar, enviar ou publicar. Vale no meu-bot e
no Claude Code Compartilhado.

## Como incluir

1. No app, abra **Módulos** e, em **Meus módulos**, cole `diegofornalha/meu-bot-navegador` e clique em **Importar pelo link**.
2. Confira a prévia (nome, versão, arquivos e commit) e clique em **Instalar**.
3. Ligue o módulo e use **Testar conexão**.
4. Na lateral, abra **Navegador** e ligue o 🤖 ("agente pode usar"). Na primeira vez o app prepara a máquina sozinho.

## O que precisa

- **O Navegador do agente na conta**: comprado no Marketplace (R$ 97 por mês). Quem administra a máquina já tem, e o
  plano Pro também o inclui.
- **Backend do meu-bot 1.18.27 ou mais novo na máquina**: é nele que o Navegador chega pelo adicional. Antes disso, só
  o Pro o libera, e o teste do módulo avisa.
- **O app com o Navegador do agente**: depois de assinar, feche e abra o app.

## O que o módulo faz na máquina

Só grava duas coisas na pasta dele (`~/.local/share/meu-bot/modulos/navegador`): as regras de como o agente usa o
Navegador (`regras.md`) e o `turno.json`, que o backend do meu-bot só junta às conversas de quem tem o adicional
`meu-bot-navegador` na licença. Não sobe serviço, não instala navegador e não lê chave nenhuma. Importar o módulo não
libera o Navegador: quem libera é a licença.

| Arquivo | Para quê |
|---|---|
| `modulos.json` | a ficha do módulo (um módulo só, como o importar pelo link pede) |
| `navegador/instalar.sh` | liga: grava as regras e o `turno.json` |
| `navegador/desinstalar.sh` | desliga: tira o que o instalador pôs |
| `navegador/testar.sh` | o botão "Testar conexão" |
| `navegador/regras.md` | as regras do agente |
| `navegador/CHANGELOG.md` | o que mudou em cada versão |
