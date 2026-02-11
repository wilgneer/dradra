# 🎯 Landing Page - Comunicação Estratégica

Landing page premium e otimizada para evento de **Comunicação, Vendas e Escala**.

## 📊 Performance Target

✅ **Google PageSpeed: 93-99 pontos**

## 🎨 Design

- **Cores:** Preto (#000000), Dourado (#D4AF37) e Branco (#FFFFFF)
- **Estilo:** Premium, minimalista e profissional
- **Responsivo:** Mobile-first design

## 📁 Estrutura de Arquivos

```
landing-page/
├── index.html          # Página principal
├── obrigado.html       # Página de confirmação
├── style.css           # Estilos principais
├── script.js           # Funcionalidades interativas
├── desempenho.js       # Otimizações de performance
├── assets/             # Imagens e recursos
└── fonts/              # Fontes personalizadas
```

## 🖼️ Imagens do Hero (necessárias)

Coloque estes arquivos na pasta `assets/`:

- `hero-desktop.webp` (recomendado 2560×800)
- `hero-mobile.webp` (arte mobile)
- `logo-triade.webp` (logo 56×56 ou 112×112)

## 🚀 Funcionalidades

### ✨ Principais
- [x] Hero responsivo (mobile e desktop)
- [x] Modal de inscrição
- [x] FAQ com accordion
- [x] Carrossel de depoimentos
- [x] Smooth scroll
- [x] Animações com shine effect
- [x] Formulário validado
- [x] Página de obrigado com countdown

### ⚡ Otimizações de Performance
- [x] Preload de recursos críticos
- [x] Lazy loading de imagens
- [x] CSS e JS minificados
- [x] Resource hints (preconnect, dns-prefetch)
- [x] Debounce/Throttle em eventos
- [x] Intersection Observer para animações
- [x] Font loading optimization
- [x] Request Idle Callback
- [x] Performance monitoring (LCP, FID, CLS)

## 🎯 Seções da Landing Page

1. **Header:** Logo + Menu de navegação
2. **Hero:** CTA principal com informações do evento
3. **Método:** 3 pilares da estratégia
4. **Resultados:** Carrossel de depoimentos
5. **Sobre:** Apresentação dos 3 palestrantes
6. **FAQ:** Perguntas e respostas
7. **Conversão:** CTA final
8. **Footer:** Informações e links

## 🛠️ Como Usar

### 1. Adicionar Imagens

Coloque as fotos dos experts e outros recursos em `/assets/`:

```
assets/
├── expert-hero.jpg        # Foto principal do expert
├── expert-1.jpg           # Dr. Daniel Rocha
├── expert-2.jpg           # Lívia Costa
└── expert-3.jpg           # Thiago Martins
```

### 2. Configurar Fontes

Se quiser usar fontes personalizadas, adicione em `/fonts/`:

```html
<!-- Em index.html -->
<link rel="preload" href="fonts/inter-var.woff2" as="font" type="font/woff2" crossorigin>
```

### 3. Personalizar Conteúdo

Edite o `index.html` para:
- Alterar textos
- Modificar data/horário do evento
- Atualizar informações de contato
- Personalizar palestrantes

### 4. Integrar Analytics

Em `script.js`, configure o Google Analytics:

```javascript
// Adicione seu código de tracking
gtag('event', 'conversion', {
    'send_to': 'AW-XXXXXXXXX/XXXXXXXXX'
});
```

### 5. Backend de Formulário

No `script.js`, linha ~85, adicione a integração:

```javascript
// Exemplo de integração com API
fetch('https://sua-api.com/inscricoes', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(data)
})
.then(response => response.json())
.then(result => {
    window.location.href = 'obrigado.html';
});
```

## 📈 Checklist de Otimização para 93-99 no PageSpeed

### Antes de Publicar:

- [ ] Comprimir todas as imagens (WebP, 80% quality)
- [ ] Minificar CSS e JS
- [ ] Habilitar GZIP/Brotli no servidor
- [ ] Configurar cache headers
- [ ] Adicionar sitemap.xml
- [ ] Configurar CDN
- [ ] Testar no Google PageSpeed Insights
- [ ] Testar no GTmetrix
- [ ] Validar HTML (W3C Validator)
- [ ] Testar responsividade (diferentes dispositivos)

### Servidor (Apache/Nginx):

```apache
# .htaccess para Apache
<IfModule mod_deflate.c>
  AddOutputFilterByType DEFLATE text/html text/css text/javascript application/javascript
</IfModule>

<IfModule mod_expires.c>
  ExpiresActive On
  ExpiresByType image/jpg "access plus 1 year"
  ExpiresByType image/jpeg "access plus 1 year"
  ExpiresByType image/gif "access plus 1 year"
  ExpiresByType image/png "access plus 1 year"
  ExpiresByType image/webp "access plus 1 year"
  ExpiresByType text/css "access plus 1 month"
  ExpiresByType application/javascript "access plus 1 month"
</IfModule>
```

## 🎨 Customização de Cores

Edite as variáveis CSS em `style.css`:

```css
:root {
    --gold: #D4AF37;        /* Dourado principal */
    --gold-light: #F4E4B5;  /* Dourado claro */
    --gold-dark: #B8941F;   /* Dourado escuro */
    --black: #000000;       /* Preto */
    --white: #FFFFFF;       /* Branco */
}
```

## 📱 Responsividade

Breakpoints configurados:
- Mobile: < 768px
- Tablet: 768px - 1023px
- Desktop: ≥ 1024px

## 🔧 Tecnologias Utilizadas

- HTML5 semântico
- CSS3 com Custom Properties
- JavaScript ES6+ (Vanilla)
- Intersection Observer API
- Performance Observer API
- Local Storage API

## 🌐 Compatibilidade

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile Browsers

## 📝 Notas Importantes

1. **WhatsApp:** Atualize o número em `index.html` (linha com `wa.me`)
2. **E-mail:** Configure o e-mail de contato no footer
3. **CNPJ:** Atualize informações legais no footer
4. **Data do Evento:** Edite a data em múltiplos lugares (hero, countdown)

## 🚀 Deploy

### Hospedagem Recomendada:
- Vercel (recomendado)
- Netlify
- GitHub Pages
- AWS S3 + CloudFront

### Deploy Rápido (Vercel):

```bash
# Instalar Vercel CLI
npm i -g vercel

# Deploy
vercel
```

## 📊 Monitoramento

Após publicar, monitore:
- Google PageSpeed Insights
- Google Search Console
- Google Analytics
- Hotjar (heatmaps)

## 🤝 Suporte

Para dúvidas ou melhorias:
- Revise a documentação inline nos arquivos
- Consulte os comentários no código
- Teste em ambiente local antes de publicar

## ✅ Checklist Pré-Lançamento

- [ ] Todas as imagens otimizadas
- [ ] Links funcionando
- [ ] Formulário testado
- [ ] Modal funcionando
- [ ] FAQ interativo
- [ ] Countdown correto
- [ ] Responsivo em todos os dispositivos
- [ ] Velocidade testada (93-99 no PageSpeed)
- [ ] SEO configurado
- [ ] Analytics implementado
- [ ] Política de Privacidade adicionada
- [ ] Termos de Uso criados

---

**Desenvolvido com foco em Performance e Conversão** 🎯⚡

**Target:** 93-99 pontos no Google PageSpeed Insights ✅
