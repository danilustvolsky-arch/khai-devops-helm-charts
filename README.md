# khai-devops-helm-charts

Helm-репозиторій чартів (Завдання 3, «DevOps та Continuous Monitoring», ХАІ, гр. 156н).

```bash
helm repo add khai https://danilustvolsky-arch.github.io/khai-devops-helm-charts
helm search repo khai --versions
```

| Чарт | Застосунок |
|---|---|
| `charts/khai-web` | [khai-devops-docker](https://github.com/danilustvolsky-arch/khai-devops-docker), образ `ghcr.io/danilustvolsky-arch/khai-devops-web` |

`image.tag: latest` у `values.yaml` — лише шаблон. Конкретну версію образу (`X.Y.<номер збірки>`),
`appVersion` і patch-версію чарта підставляє CI репозиторію застосунку; після push у `main`
workflow `release` (helm/chart-releaser-action) публікує нову версію чарта.
