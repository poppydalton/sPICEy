# KILO --- Final Delivery + Handoff

KILO is the final release and professional handoff of PepTalk, a pepper exploration application for home cooks and pepper enthusiasts.

## Final pathway

`DEV tested` → `reviewed` → `team release decision` → `MAIN` → `GitHub Actions` → `GCP production` → `verify` → `tag/release`

`v1.0-PepTalk`

## KILO artifact
- **Production app** [PepTalk Production App](https://elizabeth.barrycumbie.com/)
- **Dev app:** [Dev App](https://dandelionparade.onrender.com)
- **Final release:** [PepTalk Final Release](https://github.com/poppydalton/sPICEy/releases)
- **Capabilities:** [PepTalk Capabilities](https://github.com/poppydalton/sPICEy/issues/23)
- **Important decisions:** [PepTalk Important Decisions](https://github.com/poppydalton/sPICEy/issues/24)
- **What changed after JULIETT:** [JULIETT Updates](https://github.com/poppydalton/sPICEy/issues/22)
- **Known issues:** [PepTalk Known Issues](https://github.com/poppydalton/sPICEy/issues/21)
- **Next steps:** [PepTalk Next Steps](https://github.com/poppydalton/sPICEy/milestone/2)
- **Individual reports:** [Individual Reports](https://github.com/poppydalton/sPICEy/wiki)

## Handoff test

- **What it does:** PepTalk helps home cooks and pepper enthusiasts explore pepper varieties, compare heat levels, and find recipe-related content.
- **Users:** Home cooks and pepper enthusiasts interested in learning about peppers and using them in cooking.
- **Architecture:** HTML, CSS, JavaScript, Node.js, and Express.
- **Major dependencies:** Node.js, npm, Express, and the packages listed in `package.json`.
- **Required env variables (NO VALUES):** `MONGO_URI` — MongoDB connection string used by `server/mongo.js`.
- **Local setup:** Clone the repository and follow the project's verified setup instructions.
- **Database/data:** The previously reviewed application uses JSON files, including `data/facts.json` and `data/projects.json`, along with browser storage.
- **Deployment:** The project includes a GitHub Actions workflow named `deploy-main-to-gcp.yml` for deploying the MAIN branch to GCP. Render was also used for the development environment. Document and verify the current deployment status of each environment.
- **Integrations:** GitHub, Render, and any verified application integrations.
- **Known limitations:** Pepper information must currently be added manually because the API integration is not currently working.
- **Next moves:** Expand pepper information, improve recipe discovery, and continue developing application features.

## Ownership + lifecycle
`repo` | `domain/subdomain` | `GCP` | `MongoDB` | `Render` | `API keys` | `demo accounts`


## Final cleanup

`final backup/export if useful` | `release/tag` | `demo video/screenshots` | `remove unused collaborators` | `rotate/revoke secrets` | `delete unneeded DEV resources` | `disable unsafe demo accounts`
