# Base: wavemap container (already includes ROS Noetic + wavemap built)
ARG VERSION=latest
FROM ghcr.io/ethz-asl/wavemap_ros1:${VERSION}

ENV DEBIAN_FRONTEND=noninteractive
SHELL ["/bin/bash", "-c"]

# Fix outdated ROS apt repos and install dependencies
RUN rm -f /etc/apt/sources.list.d/ros-latest.list \
    && rm -f /etc/apt/sources.list.d/ros1-latest.list \
    && apt-key del F42ED6FBAB17C654 || true \
    && apt clean && apt autoclean \
    && apt-get update && apt-get install -y curl wget gnupg2 lsb-release \
    && curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key | gpg --dearmor -o /usr/share/keyrings/ros-archive-keyring.gpg \
    && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros/ubuntu $(lsb_release -cs) main" > /etc/apt/sources.list.d/ros.list \
    && apt-get update && apt-get install -y \
        python3-rosdep \
        python3-catkin-tools \
        build-essential \
        git \
        vim less \
        ros-noetic-pcl-ros \
        ros-noetic-pcl-conversions \
        libpcl-dev \
        libompl-dev libboost-serialization-dev libboost-filesystem-dev \
    && rm -rf /var/lib/apt/lists/*

# rosdep setup (ignore if already initialized in base)
RUN rosdep init || true && rosdep update

# Create a non-root dev user
ARG USERNAME=ci
ARG USER_UID=1000
ARG USER_GID=$USER_UID
RUN groupadd --gid $USER_GID $USERNAME && \
    useradd --uid $USER_UID --gid $USER_GID --shell /bin/bash $USERNAME && \
    cp -a /etc/skel/.bashrc /home/$USERNAME/ && \
    chown -R $USERNAME:$USERNAME /home/$USERNAME && \
    echo $USERNAME ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/$USERNAME && \
    chmod 0440 /etc/sudoers.d/$USERNAME

USER $USERNAME
WORKDIR /home/$USERNAME

# Auto-source ROS and catkin overlays
RUN echo "source /opt/ros/noetic/setup.bash" >> /home/$USERNAME/.bashrc && \
    echo "if [ -f /home/${USERNAME}/catkin_ws/devel/setup.bash ]; then source /home/${USERNAME}/catkin_ws/devel/setup.bash; fi" >> /home/$USERNAME/.bashrc