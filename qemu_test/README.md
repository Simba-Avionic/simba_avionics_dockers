# QEMU test container

Test runner for the SRP EC QEMU tests (`tools/qemu_test/` in Simba-Avionic/srp):
`qemu-system-arm` + the Python test client (pytest, doipclient, udsoncan, someipy).
The image holds only dependencies: the QEMU guest image, the EC package and the
tests are mounted at `docker run` by `tools/qemu_test/qemu_docker.sh`.

Image: `ghcr.io/simba-avionic/simba_avionics_dockers/qemu-test:<version>`.
srp pins a version in its QEMU workflows; keep this Dockerfile in sync with
`tools/qemu_test/docker/Dockerfile` in srp (used for local builds).
