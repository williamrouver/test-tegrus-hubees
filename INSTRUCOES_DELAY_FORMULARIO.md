# 📋 Instruções: Adicionar Delay de 15 Segundos no Formulário de Pesquisa

## ✨ O que foi implementado

Foi adicionada uma funcionalidade que faz o formulário de pesquisa aparecer **automaticamente após 15 segundos** que a página é carregada.

---

## 🔧 Como Implementar

### **Passo 1: Modificar o CSS**

Localize a classe `.container` no CSS (dentro da tag `<style>`) e adicione a propriedade `display: none;`:

```css
.container {
    background: linear-gradient(135deg, #fadf4b 0%, #f5d532 100%);
    border-radius: 35px;
    box-shadow: 0 20px 60px rgba(0, 0, 0, 0.15);
    max-width: 450px;
    width: 100%;
    min-height: 420px;
    padding: 50px 30px;
    display: none;  /* ← ADICIONE ESTA LINHA */
    flex-direction: column;
    justify-content: center;
    overflow: hidden;
    position: relative;
    z-index: 2147483647 !important;
    pointer-events: auto !important;
}
```

**⚠️ Importante:** Substitua `display: flex;` por `display: none;`

---

### **Passo 2: Adicionar a Função de Delay**

No final do `<script>`, logo após o código do textarea, adicione esta função:

```javascript
// ============================================
// DELAY DE EXIBIÇÃO (15 SEGUNDOS)
// ============================================
window.addEventListener('DOMContentLoaded', function() {
    setTimeout(function() {
        const container = document.querySelector('.container');
        if (container) {
            container.style.display = 'flex';
            container.style.animation = 'fadeIn 0.6s ease-in-out';
        }
    }, 15000); // 15 segundos = 15000 milissegundos
});
```

---

### **Passo 3: Onde Inserir no Código**

Adicione o código do **Passo 2** logo antes do fechamento da tag `</script>`, ficando assim:

```javascript
// ... código existente do textarea ...

const textarea = document.getElementById('problemDetails');
if (textarea) {
    textarea.addEventListener('input', function() {
        this.style.height = 'auto';
        this.style.height = (this.scrollHeight) + 'px';
    });
}

// ============================================
// DELAY DE EXIBIÇÃO (15 SEGUNDOS)
// ============================================
window.addEventListener('DOMContentLoaded', function() {
    setTimeout(function() {
        const container = document.querySelector('.container');
        if (container) {
            container.style.display = 'flex';
            container.style.animation = 'fadeIn 0.6s ease-in-out';
        }
    }, 15000);
});

</script>  <!-- ← Fechamento do script -->
</body>
</html>
```

---

## ⏱️ Personalizando o Tempo

Para alterar o tempo de delay, modifique o valor em milissegundos:

```javascript
}, 15000);  // 15 segundos
}, 30000);  // 30 segundos
}, 10000);  // 10 segundos
}, 5000);   // 5 segundos
```

**Fórmula:** Segundos × 1000 = Milissegundos

---

## ✅ Resultado Esperado

1. **Ao carregar a página:** O formulário fica invisível
2. **Após 15 segundos:** O formulário aparece com uma animação suave
3. **Usuário pode interagir:** Normalmente com todas as funcionalidades

---

## 🧪 Testando

Para testar se está funcionando:

1. Abra a página no navegador
2. Observe que o formulário **não aparece imediatamente**
3. Aguarde 15 segundos
4. O formulário deve aparecer com animação suave

---

## 📞 Suporte

Se precisar de ajustes ou tiver dúvidas sobre a implementação, entre em contato!

---

**Implementado em:** Dezembro 2025
**Versão:** 1.0
