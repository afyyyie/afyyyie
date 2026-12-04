from PIL import Image, ImageDraw
import random
import math

# Create a transparent, looping pink-block animation
W, H = 900, 130
FRAMES = 32
PINKS = ["#F78DB7", "#F5A9C9", "#E879AA", "#FBC9DD"]

frames = []

# Each block has a fixed position and a different movement phase
random.seed(12)
blocks = []

for _ in range(65):
    blocks.append({
        "x": random.randint(0, W),
        "y": random.randint(70, 120),
        "size": random.randint(5, 17),
        "height": random.randint(8, 45),
        "phase": random.uniform(0, 2 * math.pi),
        "speed": random.uniform(0.7, 1.5),
        "color": random.choice(PINKS),
    })

for frame_no in range(FRAMES):
    frame = Image.new("RGBA", (W, H), (0, 0, 0, 0))
    draw = ImageDraw.Draw(frame)

    # A soft pink baseline
    draw.line((0, 120, W, 120), fill=(247, 141, 183, 130), width=2)

    for b in blocks:
        t = frame_no / FRAMES * 2 * math.pi

        # Blocks gently bob up and down in a continuous loop
        movement = math.sin(t * b["speed"] + b["phase"])
        x = b["x"]
        y = b["y"] - movement * b["height"] * 0.45
        s = b["size"]

        # Lower blocks form a pink pixel skyline
        if b["y"] > 100:
            y = 120 - (s * 1.2 + abs(movement) * b["height"])

        alpha = int(130 + 90 * (movement + 1) / 2)
        color = tuple(
            int(b["color"][i:i+2], 16) for i in (1, 3, 5)
        ) + (alpha,)

        draw.rounded_rectangle(
            (x, y, x + s, y + s),
            radius=3,
            fill=color
        )

    frames.append(frame)

# Save as an animated GIF
frames[0].save(
    "pink_blocks.gif",
    save_all=True,
    append_images=frames[1:],
    duration=70,
    loop=0,
    disposal=2,
    optimize=True
)

print("Created pink_blocks.gif")
