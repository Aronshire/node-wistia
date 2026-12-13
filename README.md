# node-wistia

[![npm downloads](https://img.shields.io/npm/dt/node-wistia?style=for-the-badge)](https://www.npmjs.com/package/node-wistia)
[![npm version](https://img.shields.io/npm/v/node-wistia?style=for-the-badge)](https://www.npmjs.com/package/node-wistia)
[![license](https://img.shields.io/github/license/Aronshire/node-wistia?style=for-the-badge)](./LICENSE)

A lightweight Node.js wrapper for the **Wistia Data & Upload APIs**.

### Supported Endpoints

- **Data API** — [Wistia Data API Docs](https://wistia.com/support/developers/data-api)
- **Upload API** — [Wistia Upload API Docs](https://wistia.com/support/developers/upload-api)

## Installation

```bash
npm install node-wistia
```

## Usage

### Upload Video

#### From a Local File

```js
const Wistia = require('node-wistia');
const fs = require('fs');

const wistia = new Wistia('YOUR_WISTIA_API_TOKEN');

async function uploadFromFile() {
    const data = await wistia.uploadVideo({
        file: fs.createReadStream('test.mp4'),
        name: 'Sample Video Uploaded From File',
        project_id: 'YOUR_PROJECT_HASH_ID'
    });
    console.log(data);
}
```

#### From a Remote URL

```js
const Wistia = require('node-wistia');

const wistia = new Wistia('YOUR_WISTIA_API_TOKEN');

async function uploadFromUrl() {
    const data = await wistia.uploadVideo({
        url: 'https://example.com/test.mp4',
        name: 'Sample Video Uploaded From URL',
        project_id: 'YOUR_PROJECT_HASH_ID'
    });
    console.log(data);
}
```

### Get Account Data

```js
const account = await wistia.accountData();
console.log(account);

const stats = await wistia.accountStats();
console.log(stats);
```

### Get Media Data

```js
const medias = await wistia.getMedias();
console.log(medias);

const media = await wistia.getMedia('MEDIA_HASH_ID');
console.log(media);
```

### Get Project Data

```js
const projects = await wistia.getProjects();
console.log(projects);

const project = await wistia.getProject('PROJECT_HASH_ID');
console.log(project);
```

## License

Released under the [MIT License](./LICENSE).
