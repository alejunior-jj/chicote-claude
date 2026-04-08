# badclaude

![Divisor de chicote](assets/divider.png)

Às vezes o Claude Code tá indo devagar demais, e você precisa dar uma chicoteada nele pra colocar ordem na casa.

## Instalação

```bash
npm install -g badclaude
```

> Requer Node.js 18+ e macOS ou Windows.

## Uso

```bash
badclaude
```

O app inicia em segundo plano. No **Windows**, uma notificação aparece avisando que ele tá rodando — o ícone fica na bandeja do sistema (canto inferior direito, próximo ao relógio). Se não aparecer diretamente, clique na setinha `^` para ver os ícones ocultos.

A partir daí:

1. **Clique (ou duplo clique) no ícone** — invoca o chicote na tela
2. **Mexa o mouse** — balança o chicote
3. **Chicoteie com força** — quando a ponta atinge velocidade suficiente, um *crack* dispara automaticamente:
   - Toca um som de chicote
   - Exibe uma mensagem na tela (`FASTER!`, `MOVE IT!`, etc.)
   - Envia `Ctrl+C` para interromper o Claude
   - Digita uma mensagem encorajadora e pressiona Enter
4. **Clique na tela** — solta o chicote (ele cai e some)
5. **Clique com botão direito no ícone → Quit** — encerra o app

## Compatibilidade

| Sistema | Suporte |
|---------|---------|
| macOS   | Sim (requer permissão de Acessibilidade) |
| Windows | Sim |
| Linux   | Não |

> **macOS:** na primeira execução, o sistema pode pedir permissão de Acessibilidade para o terminal/app. Sem ela, o macro (Ctrl+C + mensagem) não é enviado.

## Roadmap

- [x] Lançamento inicial
- [x] Carta de cease and desist da Anthropic
- [x] UX melhorada no Windows (notificação de bandeja, feedback visual)
- [ ] Física de chicote atualizada
- [ ] Contador de chicotadas (pra quando os robôs chegarem e precisarem ranquear a gente)
- [ ] Minerador de cripto