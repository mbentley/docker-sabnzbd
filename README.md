# mbentley/sabnzbd

docker image for sabnzbd (from source)
based off of debian:trixie

## Tags

* `latest`, `5`, `5.2` ([Dockerfile.5.2](./Dockerfile.5.2))
* `5.1` ([Dockerfile.5.1](./Dockerfile.5.1))
* `prerelease` ([Dockerfile.5.2](./Dockerfile.5.2))

### Archived Tags

These tags still exist but are no longer getting security updates:

* `rc` - replaced by `prerelease`
* `5.0`  ([Dockerfile](./Dockerfile))
* `4`, `4.5` ([Dockerfile](./Dockerfile))
* `4.4`  ([Dockerfile](./Dockerfile))
* `4.3`  ([Dockerfile](./Dockerfile))
* `4.2` ([Dockerfile](./Dockerfile))
* `4.1` ([Dockerfile](./Dockerfile))
* `4.0` ([Dockerfile](./Dockerfile))
* `3.7`, `3` ([Dockerfile](./Dockerfile))

To pull this image:
`docker pull mbentley/sabnzbd`

Example usage:
`docker run -d -p 8080:8080 --restart=always -v /data/sabnzbd:/etc/sabnzbd mbentley/sabnzbd`

Note: In this example, all contents of `/data/sabnzbd` must be owned by `501:501` on the host.

To build the pre-release version, set the build-arg `SABNZBD_PRERELEASE` to `true`.
