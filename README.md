# ⏳ Countdown Timer – Cronômetro Regressivo

Um aplicativo web de cronômetro regressivo que permite ao usuário selecionar uma data e hora futura e acompanhar em tempo real quanto tempo falta para o evento, exibindo **meses, dias, horas, minutos e segundos** restantes.

---

## 🚀 Funcionalidades Implementadas

- ✅ **Seletor de data e hora** (datetime-local) com validação de data mínima
- ✅ **Cronômetro regressivo em tempo real** com atualização a cada segundo
- ✅ **Exibição de 5 unidades**: Meses, Dias, Horas, Minutos e Segundos
- ✅ **Barra de progresso** visual com percentual decorrido
- ✅ **Informações do evento** com data formatada em português
- ✅ **Mensagens de status** para:
  - Data já passada (alerta com formatação)
  - Evento chegando (confete animado)
  - Campo vazio (aviso de validação)
- ✅ **Efeito de confete** quando o cronômetro atinge zero
- ✅ **Botão de reset** para limpar e reiniciar a contagem
- ✅ **Suporte a teclado** (Enter no campo de data para iniciar)
- ✅ **Design responsivo** adaptado para mobile e desktop
- ✅ **Animações suaves** com CSS transitions
- ✅ **Acessibilidade**: atributos ARIA, `aria-live`, `role="alert"`, `role="progressbar"`
- ✅ **Suporte a `prefers-reduced-motion`** para usuários com preferência de movimento reduzido
- ✅ **Cálculo preciso de meses** usando diferença de anos e meses do calendário

---

## 📂 Estrutura do Projeto

```
.
├── index.html    # Aplicação completa (HTML + CSS + JS inline)
└── README.md     # Documentação do projeto
```

---

## 🌐 Endpoints e Parâmetros

| URI | Descrição |
|-----|-----------|
| `/index.html` | Página principal do cronômetro regressivo |

Este é um site **totalmente estático** (frontend-only). Não há APIs ou endpoints de backend.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Uso |
|------------|-----|
| **HTML5** | Estrutura semântica da página |
| **CSS3** | Estilização, animações, layout responsivo, variáveis CSS |
| **JavaScript (Vanilla)** | Lógica do cronômetro, manipulação de DOM, cálculo de datas |
| **Font Awesome 6.4** | Ícones (CDN via jsDelivr) |
| **Google Fonts (Inter)** | Tipografia moderna (CDN) |

---

## 📱 Funcionalidades Não Implementadas

- ❌ **Persistência de dados**: Atualmente a data do evento não é salva entre recarregamentos da página (poderia usar `localStorage` ou a RESTful Table API)
- ❌ **Múltiplos eventos simultâneos**: O app suporta apenas um evento por vez
- ❌ **Notificações do navegador** (Notification API / Push): Não há alerta sonoro ou notificação quando o evento chega
- ❌ **Compartilhamento**: Não há botão para compartilhar a contagem regressiva
- ❌ **Tema escuro/claro**: Apenas tema escuro disponível

---

## 🔜 Próximos Passos Recomendados

1. **Salvar no localStorage**: Persistir a data do evento para que sobreviva a reloads
2. **Usar a RESTful Table API**: Criar uma tabela `events` para armazenar múltiplos eventos com nome e data
3. **Suporte a múltiplos eventos**: Permitir que o usuário crie e gerencie várias contagens regressivas
4. **Notificações via Web API**: Disparar `Notification` quando o cronômetro zerar
5. **Modo tela cheia / widget**: Exibir apenas o contador em tela cheia para uso em painéis/kiosks
6. **Adicionar som**: Tocar um alarme ou som quando a contagem chegar a zero

---

## 🎯 Como Usar

1. Abra `index.html` no navegador
2. Clique no campo de data/hora e selecione uma data **futura**
3. Clique em **"Iniciar"** (ou pressione Enter)
4. Acompanhe o cronômetro regressivo em tempo real
5. Quando a contagem zerar, confetes serão lançados! 🎉
6. Use o botão **"Resetar"** para começar uma nova contagem

---

Feito com ❤️ – Countdown Timer
