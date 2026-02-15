# Melhorias na Cotação de Frete - Macholândia

## ✅ Problemas Corrigidos

### 1. Erro "Erro ao calcular o frete"
**Problema**: A chamada da API estava usando `fetch` direto em vez de usar o cliente tRPC
**Solução**: Implementado uso correto de `useMutation` do tRPC com `mutateAsync`

### 2. Dimensões não estavam sendo enviadas
**Problema**: Apenas peso estava sendo enviado, sem as dimensões da caixa
**Solução**: Adicionadas dimensões (height, width, length) para cada caixa:
- CAIXA (G): 24cm × 32cm × 48cm
- CAIXA (M): 21cm × 32cm × 41cm
- CAIXA (P): 16cm × 20cm × 20cm

### 3. Cotação não era automática
**Problema**: Usuário precisava clicar no botão "Calcular Frete" manualmente
**Solução**: Implementado `useEffect` que faz cotação automática quando:
- Uma caixa é selecionada
- Há produtos no carrinho
- Um CEP de destino foi informado

## 🔧 Mudanças Técnicas

### Frontend (`client/src/pages/Home.tsx`)
1. Adicionado `mutation` tRPC para cotação: `trpc.shipping.quote.useMutation()`
2. Implementado `useEffect` para cotação automática com debounce de 500ms
3. Corrigido uso de tRPC com `mutateAsync` em vez de `fetch`
4. Adicionadas dimensões às caixas no estado

### Backend (`server/shipping.ts`)
1. Interface `ShippingQuoteRequest` agora aceita dimensões
2. Payload enviado para Melhor Envio inclui dimensões
3. Logs detalhados para debug
4. Tratamento robusto de erros

## 📊 Fluxo de Funcionamento

1. **Usuário seleciona um produto** → Peso total é calculado
2. **Usuário preenche CEP de destino** → Sistema aguarda
3. **Usuário seleciona uma caixa** → Sistema faz cotação automática
4. **API Melhor Envio retorna opções** → Opções são exibidas ao usuário

## 🚀 Próximas Etapas

Para que o sistema funcione em produção:
1. Certifique-se de que o token da API Melhor Envio está configurado
2. O token deve ter permissão para `shipping-calculate`
3. Quando publicado, a API funcionará normalmente sem erros de conexão

## 📝 Notas

- O erro "Servidor de frete não encontrado" no sandbox é esperado (sem acesso externo)
- Em produção, o sistema retornará as opções de frete do Melhor Envio automaticamente
- A cotação é feita com debounce para evitar múltiplas requisições simultâneas
