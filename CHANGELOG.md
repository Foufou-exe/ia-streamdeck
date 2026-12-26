# Changelog

## [1.0.3](https://github.com/Foufou-exe/ia-streamdeck/compare/v1.0.2...v1.0.3) (2026-12-26)


### Corrections

* **deps:** bump ws from 8.23.0 to 8.23.4 in /plugin ([8202ce2](https://github.com/Foufou-exe/ia-streamdeck/commit/8202ce29a5e811ff2479d75a26dbed9022de23a4))
* **deps:** bump ws from 8.23.0 to 8.23.4 in /plugin ([#19](https://github.com/Foufou-exe/ia-streamdeck/issues/19)) ([6bcdc80](https://github.com/Foufou-exe/ia-streamdeck/commit/6bcdc8029a3981ae678c96b1ccb28c2a76e9613f))

## [1.0.2](https://github.com/Foufou-exe/ia-streamdeck/compare/v1.0.1...v1.0.2) (2026-12-01)


### Corrections

* **deps:** bump ws from 8.22.2 to 8.23.0 in /plugin ([9bf5b4e](https://github.com/Foufou-exe/ia-streamdeck/commit/9bf5b4ee0bb4203e8c0b358b25fb789be9368234))

## [1.0.1](https://github.com/Foufou-exe/ia-streamdeck/compare/v1.0.0...v1.0.1) (2026-11-11)


### Corrections

* corriger les UUID d'actions et la faille de ws ([a447f35](https://github.com/Foufou-exe/ia-streamdeck/commit/a447f35bce11bb709fce1d80a77baa45a31be849))

## 1.0.0 - 2026-11-11

- Page **ChatGPT** avec sa mascotte bleu-violet et ses 8 touches animées.
- Touches « Prompt IA » :
  - appui long vers l'autre assistant ;
  - ChatGPT disponible comme cible ;
  - attente automatique adaptée à l'app ou au navigateur.
- Profil **Profil IA** dédié (pages Claude et ChatGPT), généré depuis `profils/profil-ia.json`.
- Action **Prompt IA** configurable : modèle, prompt, source du texte, cible, envoi automatique, attente.
- Remplace les multi-actions Ctrl+C / lien / délai de 3 s / Ctrl+V.
- Attend que la fenêtre soit au premier plan au lieu d'un délai fixe.
- Restaure le presse-papiers après l'envoi.
- Molettes Défiler, Zoom, Volume et Dictée avec une grande barre dynamique (172 × 18 px) sur l'écran tactile.
- Volume réel de Windows, couper / rétablir à l'appui.
