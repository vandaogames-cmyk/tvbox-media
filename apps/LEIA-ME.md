# APKs para atualizar nas caixas

Coloque aqui o APK novo e registre no `apps.json` (na raiz):

```
{
  "versao": 2,
  "apps": [
    { "pacote": "com.exemplo.app", "versao": 123, "arquivo": "apps/exemplo-1.2.3.apk" }
  ]
}
```

- `pacote`: nome do pacote do app (ex.: com.netflix.mediaclient).
- `versao`: número da versão (versionCode) do APK novo. A caixa só instala se for maior que o que ela tem.
- `arquivo`: caminho do APK dentro do repositório.
- Aumente o `versao` de cima a cada mudança.

O app novo tem que ter a mesma assinatura do que está na caixa (APK oficial do mesmo app).
