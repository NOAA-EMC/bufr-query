FROM python:3.12-trixie

ARG GSL_LITE_REF=v1.1.0
ARG NCEPLIBS_BUFR_REF=v12.3.0

RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential ca-certificates cmake curl ecbuild gdb gfortran git \
      libeckit-dev libeigen3-dev libnetcdf-c++4-dev libnetcdf-dev \
      libopenmpi-dev netcdf-bin openmpi-bin pybind11-dev && \
    rm -rf /var/lib/apt/lists/*

RUN git clone --depth 1 --branch "${GSL_LITE_REF}" \
      https://github.com/gsl-lite/gsl-lite.git /tmp/gsl-lite && \
    cmake -S /tmp/gsl-lite -B /tmp/gsl-lite/build -DGSL_LITE_OPT_BUILD_TESTS=OFF && \
    cmake --install /tmp/gsl-lite/build && \
    rm -rf /tmp/gsl-lite

RUN git clone --depth 1 --branch "${NCEPLIBS_BUFR_REF}" \
      https://github.com/NOAA-EMC/NCEPLIBS-bufr.git /tmp/NCEPLIBS-bufr && \
    cmake -S /tmp/NCEPLIBS-bufr -B /tmp/NCEPLIBS-bufr/build \
      -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTING=OFF && \
    cmake --build /tmp/NCEPLIBS-bufr/build --parallel 4 && \
    cmake --install /tmp/NCEPLIBS-bufr/build && \
    rm -rf /tmp/NCEPLIBS-bufr && ldconfig

RUN curl -fsSL https://gitlab.com/remikz/nccmp/-/archive/1.11.0.1/nccmp-1.11.0.1.tar.gz -o /tmp/nccmp.tar.gz && \
    echo "e95beaf1f5411e6dc49014b70acf7939e07fc8f044e9e550d21f67a34069857b  /tmp/nccmp.tar.gz" | sha256sum -c - && \
    mkdir /tmp/nccmp && tar -xzf /tmp/nccmp.tar.gz -C /tmp/nccmp --strip-components=1 && \
    cmake -S /tmp/nccmp -B /tmp/nccmp/build -DCMAKE_BUILD_TYPE=Release && \
    cmake --build /tmp/nccmp/build --parallel 4 && \
    cmake --install /tmp/nccmp/build && \
    rm -rf /tmp/nccmp /tmp/nccmp.tar.gz

RUN python -m pip install --no-cache-dir netCDF4 numpy pandas pvlib pyyaml wxflow

RUN useradd -ms /bin/bash developer
USER developer
WORKDIR /home/developer

ENV BUILD_DIR=/home/developer/build-container
ENV PATH="${BUILD_DIR}/bin:${PATH}" \
    LD_LIBRARY_PATH="${BUILD_DIR}/lib" \
    PYTHONPATH="${BUILD_DIR}/lib/python3.12/site-packages"
