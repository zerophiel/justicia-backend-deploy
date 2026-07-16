# justicia-backend-deploy

Repo konfigurasi deployment KHUSUS `justicia-backend` — bagian dari **Project
Justicia**, rangkaian belajar Kubernetes end-to-end.

Repo ini **tidak berisi template Kubernetes apapun** — hanya satu file
[`values.yaml`](values.yaml) yang menjawab "apa yang mau di-deploy" (image tag,
resource, path health check, dst) untuk backend. "Bagaimana cara deploy-nya"
(struktur Deployment/Service/ConfigMap) ada di chart terpisah, repo
[justicia-helm-charts](https://github.com/zerophiel/justicia-helm-charts) (path
`charts/web-app`).

## Kenapa dipisah sejauh ini (chart vs values, backend vs frontend)?

- **Chart terpisah dari values**: siapa yang boleh mengubah *struktur* Deployment
  (chart) bisa berbeda dari siapa yang boleh mengubah *image tag/resource* aplikasi
  produksi (values di repo ini) — pemisahan tanggung jawab yang lazim di GitOps
  multi-repo/multi-tim.
- **Backend terpisah dari frontend**: riwayat commit (`git log`) di repo ini murni
  berisi perubahan konfigurasi/rilis backend — tidak tercampur dengan perubahan
  frontend yang sama sekali tidak relevan buat siapa yang cuma peduli backend.

## Bagaimana repo ini benar-benar dipakai

Repo ini TIDAK di-apply manual lewat `kubectl` atau `helm install`. Ia dirujuk sebagai
salah satu `source` dalam **ArgoCD multi-source Application** yang didefinisikan di
repo [justicia-argocd-apps](https://github.com/zerophiel/justicia-argocd-apps)
(`apps/justicia-backend.yaml`):

```yaml
sources:
  - repoURL: https://github.com/zerophiel/justicia-helm-charts
    path: charts/web-app
    helm:
      valueFiles:
        - $values/values.yaml
  - repoURL: https://github.com/zerophiel/justicia-backend-deploy   # repo ini
    ref: values
```

ArgoCD menggabungkan chart dari source pertama dengan `values.yaml` dari repo ini
(source kedua, dirujuk lewat `$values`) setiap kali salah satu dari kedua repo
berubah — push commit ke repo ini otomatis memicu ArgoCD re-sync backend (berkat
`syncPolicy.automated.selfHeal` di Application-nya).

## Uji coba lokal (render manifest tanpa apply ke cluster)

Butuh clone repo `justicia-helm-charts` di sebelah repo ini:

```bash
helm template justicia-backend ../justicia-helm-charts/charts/web-app -f values.yaml
```
