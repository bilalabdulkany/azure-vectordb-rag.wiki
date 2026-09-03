Welcome to the azure-vectordb-rag wiki!

npm install -g npm-pack-all


Create a temporary folder and download the [chromadb package from npm](https://www.npmjs.com/package/chromadb):

mkdir chroma-download
cd chroma-download
npm install chromadb


Move into the installed package directory and bundle it all into a single file:

cd node_modules/chromadb
npm-pack-all

Phase 2: On the Offline Windows PC

cd C:\my-project
npm install ./chromadb-3.5.0.tgz --offline




npm install ./chromadb-3.5.0.tgz --offline

