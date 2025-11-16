# Melhorias Implementadas - LLM Evals

## Resumo
Foram implementadas três principais melhorias mantendo completamente o UI/UX atual do projeto:

## 1. 🎯 Seleção de Colunas na Importação

### O que foi adicionado:
- **Modal de Configuração de Importação** que aparece automaticamente após o upload do CSV
- **Seleção de Coluna de Input**: Radio buttons para escolher qual coluna usar como input
- **Seleção de Coluna de Output**: Radio buttons para escolher qual coluna usar como output do LLM
- **Seleção de Metadados**: Checkboxes para selecionar colunas adicionais que deseja visualizar
- **Auto-detecção inteligente**: O sistema detecta automaticamente as colunas `input` e `llm_output`, mas permite customização total

### Como funciona:
1. Faça upload do arquivo CSV normalmente
2. Um modal aparecerá mostrando todas as colunas detectadas
3. Selecione qual coluna usar para Input e Output
4. Opcionalmente, selecione colunas de metadados que deseja visualizar
5. As colunas de avaliação (`evaluation`, `labels`, etc.) são automaticamente excluídas da seleção de metadados

### Visualização de Metadados:
- Os metadados selecionados aparecem abaixo do "LLM Output" durante a avaliação
- Formato limpo e organizado: **Nome da Coluna:** Valor
- Só aparece se metadados forem selecionados

---

## 2. 📐 Controles de Ajuste de Visualização

### O que foi adicionado:
- **Controles de Tamanho** no header da interface de avaliação
- Botões **+** e **−** para aumentar/diminuir o tamanho das caixas de visualização
- **Indicador visual** mostrando a porcentagem atual (ex: 100%, 120%, 80%)

### Como funciona:
- **Range**: 50% a 200% do tamanho original
- **Incremento**: 10% por clique
- **Transição suave**: Animação CSS ao ajustar o tamanho
- **Aplicação global**: Afeta tanto Input quanto Output simultaneamente

### Localização:
- Os controles estão posicionados no header de avaliação, entre o progresso e os botões de navegação
- Design consistente com o restante da interface

---

## 3. 🔄 Ajuste de Sequência/Ordem dos Itens

### O que foi adicionado:
- **Opções de Ordenação** no modal de configuração de importação
- Três modos disponíveis:
  - **Sequencial** (padrão): Ordem original do CSV
  - **Aleatória**: Embaralha os itens usando algoritmo Fisher-Yates
  - **Reversa**: Inverte a ordem dos itens

### Como funciona:
1. No modal de configuração (após upload do CSV), há uma seção "Ordem de Apresentação"
2. Selecione o tipo de ordenação desejado
3. A ordenação é aplicada antes de iniciar a avaliação
4. Útil para:
   - **Aleatória**: Eliminar viés de ordem em avaliações
   - **Reversa**: Revisar itens do fim para o início
   - **Sequencial**: Manter ordem original

---

## 📊 Resumo Técnico das Mudanças

### CSS Adicionado:
- Variáveis CSS para controle de tamanho (`--display-scale`, `--display-min-height`, `--display-max-height`)
- Estilos para modal de seleção de colunas
- Estilos para controles de visualização
- Estilos para opções de sequência
- ~170 linhas de CSS novo

### HTML Adicionado:
- Modal completo de seleção de colunas (`#column-selection-overlay`)
- Controles de tamanho no header (`view-controls`)
- Seção de metadados na visualização (`#metadata-section`)
- ~60 linhas de HTML novo

### JavaScript Adicionado:
- Novas variáveis de estado no constructor:
  - `displayScale`
  - `headers`
  - `selectedInputColumn`
  - `selectedOutputColumn`
  - `selectedMetadataColumns`
  - `sequenceOrder`
- Novas funções:
  - `showColumnSelectionModal()`: Exibe modal de seleção
  - `confirmColumnSelection()`: Processa seleção do usuário
  - `applySequenceOrder()`: Aplica ordenação escolhida
  - `adjustDisplaySize()`: Ajusta tamanho da visualização
- Modificações em funções existentes:
  - `parseCSV()`: Chama modal em vez de ir direto para preview
  - `findInputColumn()` e `findOutputColumn()`: Usam colunas selecionadas
  - `loadCurrentItem()`: Exibe metadados selecionados
- Event listeners para novos controles
- ~185 linhas de JavaScript novo

### Total:
- **+415 linhas** de código adicionadas
- **0 linhas** de código existente removidas
- **Compatibilidade mantida**: Todas as funcionalidades antigas continuam funcionando
- **UI/UX preservado**: Design e experiência do usuário mantidos

---

## 🎨 Compatibilidade com Temas

Todas as novas funcionalidades respeitam completamente:
- ✅ Modo claro/escuro
- ✅ Variáveis de cor do sistema
- ✅ Font scaling existente
- ✅ Design responsivo
- ✅ Tradução multilíngue (estrutura pronta, textos em PT)

---

## 🚀 Como Usar as Novas Funcionalidades

### Passo a Passo:
1. **Abra o arquivo** `llm-evals-standalone.html` no navegador
2. **Importe seu CSV** normalmente
3. **Configure as colunas** no modal que aparece:
   - Selecione Input e Output
   - Marque metadados desejados
   - Escolha a ordem de apresentação
4. **Clique em "Continuar"**
5. Durante a avaliação, **ajuste o tamanho** usando os botões + e − no header
6. **Veja os metadados** (se selecionados) abaixo do LLM Output

---

## 📝 Notas Importantes

- As melhorias são **100% compatíveis** com CSVs exportados anteriormente
- Se um CSV já contém avaliações, elas serão carregadas normalmente
- A seleção de colunas é **obrigatória** apenas para Input/Output
- Metadados são **opcionais**
- A ordenação pode ser mudada importando o CSV novamente

---

## 🔧 Personalização Futura

As seguintes áreas estão prontas para expansão:
- Adicionar mais opções de ordenação (por coluna específica, etc.)
- Traduzir textos do modal para EN e ES
- Salvar preferências de colunas no localStorage
- Permitir reorganizar ordem manualmente (drag-and-drop)
- Adicionar filtros por metadados
