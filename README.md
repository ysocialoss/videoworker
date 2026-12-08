# videoworker

> *The ysocial worker that will transcode uploaded videos into files that are easy to stream.*

This repository is reserved for video processing. It does not contain an implementation yet.


## Highlights

- Planned home for transcoding uploaded videos into streamable formats
- Will run as a separate worker next to the API, like [nsfwcheck](https://git.ysocial.cc/nsfwcheck) and [transcription](https://git.ysocial.cc/transcription)


## Overview

ysocial keeps heavy media work out of the API process. Image screening and voice transcription already run as their own services; video transcoding is planned to follow the same pattern. Until code lands here, videos are not transcoded.


## Usage

Nothing to run yet.


## Installation

```sh
git clone https://git.ysocial.cc/videoworker
```


## Contributing

Open an issue to discuss the design before sending a pull request.


## Further reading

- [Architecture](https://docs.ysocial.cc/introduction/architecture)
- [Media](https://docs.ysocial.cc/guides/media)
