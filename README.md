# 🌍 X-Kubestronaut Community Map

Welcome to **x-kubestronaut**, a community initiative by [KSUG.AI](https://ksug.ai/?ref=github) celebrating people around the world who previously earned the [Kubestronaut](https://kb.ksug.ai) title and whose Kubestronaut status has since lapsed.

Your experience, knowledge and contributions to the Kubernetes community continue beyond the lifetime of a certification. Join the map to recognize your achievement and connect with fellow former Kubestronauts.

## 📥 How to submit your profile

1. You previously held the Kubestronaut title and no longer hold active Kubestronaut status.
2. Fork this repository.
3. Add your own profile to the end of `users.json` and optionally upload an avatar to `avatars/`.
4. Submit a pull request for review.

### JSON format

Add a new entry to the end of the JSON array in `users.json`. Here's an example. 

```json
{
  "name": "Yongkang He",
  "github": "yongkanghe",
  "certs": ["x-kubestronaut", "kubestrong", "awstronaut"],
  "city": "Melbourne",
  "country": "Australia",
  "date": "2026-12-18",
  "bio": "Founder @KSUG.AI | Creator @kubestrong & @awstronaut | x-kubestronaut | AWS Builder | Azure MVP | Google GDE | Alibaba MVP | Multi-Cloud | Community Reach | DevRel | 300K Social Reach",
  "twitter": "yongkanghe",
  "linkedin": "yongkanghe",
  "website": "https://ksug.ai",
  "avatar": "/avatars/yongkanghe.png"
}
```

### Field descriptions

| Field | Required | Description |
|---|---|---|
| `name` | Yes | Full name or display name |
| `github` | No | GitHub username for fallback avatar |
| `certs` | Yes | Include the code `x-kubestronaut` |
| `city` | Yes | City of residence |
| `country` | Yes | Country name matching the map |
| `date` | Yes | Date you originally earned Kubestronaut status (YYYY-MM-DD) |
| `bio` | No | Short bio, up to 500 characters |
| `twitter` | No | Twitter/X handle without @ |
| `linkedin` | No | LinkedIn username |
| `website` | No | Personal or portfolio website |
| `avatar` | No | Path to your image in /avatars/ |

### Avatar guidelines

- Upload a PNG, JPG or JPEG to `avatars/`.
- Maximum size is 500 KB. Use a square image, ideally 200×200 pixels.
- If you omit the avatar, the map can use your GitHub profile picture or the default avatar.

### Pull request tips

- Append your own profile at the end of the JSON array.
- Check that the JSON is valid and the avatar path matches the filename.
- Use a clear commit message, such as `add: example-member to x-kubestronaut map`.

For help, see the [GitHub pull request guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests).

## Stay connected

- [awstronaut](https://awstronaut.com/?ref=github) & [Kubestrong](https://kubestrong.com/?ref=github) both created by [KSUG.AI](https://ksug.ai/?ref=github) - KubeSmart & AI User Group

<sub>KSUG.AI is an independent community and is not affiliated with or endorsed by CNCF. Kubernetes and K8s are registered trademarks of The Linux Foundation.</sub>
