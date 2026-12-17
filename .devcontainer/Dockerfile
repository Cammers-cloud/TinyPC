
FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y \
    qemu-system-x86 \
    qemu-utils \
    novnc \
    websockify \
    ca-certificates \
    procps \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

RUN mkdir -p /opt/tiny10

RUN cat > /opt/tiny10/start.sh <<'EOF'
#!/bin/bash
set -e

WORKSPACE="${WORKSPACE_DIR:-/workspaces}"
DISK="$WORKSPACE/.tiny10/tiny10.qcow2"

mkdir -p "$WORKSPACE/.tiny10"

# Create persistent virtual disk
if [ ! -f "$DISK" ]; then
    qemu-img create -f qcow2 "$DISK" 40G
fi

# Start browser-accessible display
websockify --web=/usr/share/novnc \
    6080 127.0.0.1:5900 &

sleep 2

# Find user-provided Tiny10 ISO
ISO="$(find "$WORKSPACE" -maxdepth 2 \
    -type f -iname 'tiny10*.iso' -print -quit)"

echo "=================================="
echo "       TINY10 VIRTUAL MACHINE"
echo "=================================="
echo "Disk: $DISK"
echo "RAM: 2048 MB"
echo "CPU: 2 cores"
echo "Display: noVNC port 6080"

if [ -n "$ISO" ]; then
    echo "Booting installer: $ISO"
    exec qemu-system-x86_64 \
        -machine pc \
        -accel tcg,thread=multi \
        -cpu qemu64 \
        -smp 2 \
        -m 2048 \
        -vga std \
        -display none \
        -vnc 127.0.0.1:0 \
        -drive file="$DISK",format=qcow2,if=ide \
        -cdrom "$ISO" \
        -boot order=d \
        -nic user,model=e1000
else
    echo "Booting installed Tiny10 from disk..."
    exec qemu-system-x86_64 \
        -machine pc \
        -accel tcg,thread=multi \
        -cpu qemu64 \
        -smp 2 \
        -m 2048 \
        -vga std \
        -display none \
        -vnc 127.0.0.1:0 \
        -drive file="$DISK",format=qcow2,if=ide \
        -boot order=c \
        -nic user,model=e1000
fi
EOF

RUN chmod +x /opt/tiny10/start.sh

EXPOSE 6080

CMD ["/opt/tiny10/start.sh"]
