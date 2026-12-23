# danhchogs[index.html](https://github.com/user-attachments/files/36764716/index.html)
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">

https://github.com/user-attachments/assets/dcde1055-63ee-4410-b720-1c3d3c588e39


    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Thiệp Giáng Sinh 3D - Papercraft Diorama</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@700&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html, body {
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: #140c1c;
            font-family: 'Inter', sans-serif;
            touch-action: none;
            user-select: none;
            -webkit-user-select: none;
        }

        #canvas-container {
            position: fixed;
            inset: 0;
            width: 100vw;
            height: 100vh;
            z-index: 1;
            cursor: default;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        /* Rèm sân khấu cắt giấy (Paper Theatre Veil) kéo mở 2 bên trong 3.5 giây */
        #opening-curtain {
            position: fixed;
            inset: 0;
            z-index: 50;
            display: flex;
            pointer-events: none;
            overflow: hidden;
        }

        .curtain-panel {
            position: relative;
            width: 52%;
            height: 100%;
            background:
                repeating-linear-gradient(
                    90deg,
                    rgba(0, 0, 0, 0.14) 0px,
                    rgba(0, 0, 0, 0.02) 18px,
                    rgba(255, 220, 200, 0.06) 36px,
                    rgba(0, 0, 0, 0.14) 54px
                ),
                linear-gradient(160deg, #7d1d2d 0%, #5b1422 55%, #3d0c17 100%);
            box-shadow: inset 0 0 60px rgba(0, 0, 0, 0.55);
            transition: transform 3.5s cubic-bezier(0.22, 1, 0.36, 1);
            display: flex;
            align-items: center;
        }

        .curtain-left {
            transform: translateX(0%);
            border-right: 6px solid #e9d2a9;
            justify-content: flex-end;
        }

        .curtain-right {
            transform: translateX(0%);
            border-left: 6px solid #e9d2a9;
            justify-content: flex-start;
            margin-left: -4%;
        }

        #opening-curtain.opened .curtain-left {
            transform: translateX(-106%);
        }

        #opening-curtain.opened .curtain-right {
            transform: translateX(106%);
        }

        .curtain-label {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 52;
            font-family: 'Dancing Script', cursive;
            font-size: clamp(2.4rem, 7vw, 4.8rem);
            color: #fff6e6;
            text-shadow: 0 4px 18px rgba(0, 0, 0, 0.55), 0 0 28px rgba(255, 214, 153, 0.65);
            letter-spacing: 1px;
            pointer-events: none;
            opacity: 1;
            transition: opacity 1.8s ease, transform 2.2s ease;
        }

        .curtain-label.opened {
            opacity: 0;
            transform: translate(-50%, -56%) scale(1.06);
        }

        /* Thanh điều khiển 3 nút kiểu giấy thủ công & thủy tinh mờ */
        #ui-bottom {
            position: fixed;
            bottom: 18px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 30;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 9px;
            width: max-content;
            max-width: calc(100vw - 20px);
        }

        #audio-hint {
            padding: 5px 14px;
            border-radius: 999px;
            background: rgba(255, 241, 214, 0.9);
            border: 1px solid rgba(173, 128, 82, 0.45);
            color: #543722;
            font-size: 0.76rem;
            font-weight: 500;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
            animation: floatHint 2.2s ease-in-out infinite;
            transition: opacity 0.45s ease, transform 0.45s ease;
            pointer-events: none;
        }

        #audio-hint.hidden {
            opacity: 0;
            transform: translateY(6px);
        }

        @keyframes floatHint {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-3px); }
        }

        #controls-bar {
            display: flex;
            align-items: center;
            justify-content: center;
            flex-wrap: wrap;
            gap: 8px;
            padding: 7px 10px;
            border-radius: 999px;
            background: rgba(242, 229, 206, 0.86);
            border: 1.5px solid rgba(154, 118, 82, 0.5);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            box-shadow: 0 10px 28px rgba(0, 0, 0, 0.42), inset 0 1px 0 rgba(255, 255, 255, 0.75);
        }

        .ctrl-btn {
            appearance: none;
            border: 1px solid rgba(140, 102, 68, 0.35);
            background: linear-gradient(180deg, #fffaf0 0%, #efe1c9 100%);
            color: #3f2b1d;
            font-family: 'Inter', sans-serif;
            font-size: 0.81rem;
            font-weight: 600;
            padding: 8px 14px;
            border-radius: 999px;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            white-space: nowrap;
            transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
            box-shadow: 0 2px 6px rgba(65, 42, 22, 0.16);
        }

        .ctrl-btn:hover {
            background: linear-gradient(180deg, #ffffff 0%, #f5e6cb 100%);
            transform: translateY(-1px);
            box-shadow: 0 5px 12px rgba(65, 42, 22, 0.24);
        }

        .ctrl-btn:active {
            transform: translateY(1px) scale(0.97);
        }

        .ctrl-btn.active {
            background: linear-gradient(180deg, #c94c4c 0%, #9b2c2c 100%);
            border-color: #7d1d1d;
            color: #fffaf0;
        }

        .ctrl-btn.btn-letter-accent {
            background: linear-gradient(180deg, #a83244 0%, #781c2b 100%);
            border-color: #5c131f;
            color: #fff6e6;
        }

        .ctrl-btn.btn-letter-accent:hover {
            background: linear-gradient(180deg, #bf3b4f 0%, #8e2334 100%);
        }

        /* =====================================================================
           TÍNH NĂNG MỞ THƯ GIẤY THỦ CÔNG (PAPERCRAFT ENVELOPE & LETTER)
           ===================================================================== */
        #letter-modal {
            position: fixed;
            inset: 0;
            z-index: 80;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            background: rgba(16, 10, 22, 0.72);
            backdrop-filter: blur(8px);
            -webkit-backdrop-filter: blur(8px);
            opacity: 0;
            visibility: hidden;
            pointer-events: none;
            transition: opacity 0.45s ease, visibility 0.45s ease;
        }

        #letter-modal.visible {
            opacity: 1;
            visibility: visible;
            pointer-events: auto;
        }

        .envelope-scene {
            position: relative;
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 18px;
            perspective: 1200px;
            transform: scale(0.88) translateY(24px);
            transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1);
        }

        #letter-modal.visible .envelope-scene {
            transform: scale(1) translateY(0);
        }

        .envelope-hint {
            padding: 6px 16px;
            border-radius: 999px;
            background: rgba(255, 245, 228, 0.92);
            color: #5a272f;
            font-size: 0.82rem;
            font-weight: 600;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.3);
            transition: opacity 0.35s ease, transform 0.35s ease;
            pointer-events: none;
        }

        .envelope-wrapper.opened ~ .envelope-hint {
            opacity: 0;
            transform: translateY(-6px);
        }

        /* Khối phong bì giấy kraft 3D */
        .envelope-wrapper {
            position: relative;
            width: min(88vw, 395px);
            height: min(58vw, 258px);
            min-height: 215px;
            cursor: pointer;
            transform-style: preserve-3d;
            transition: transform 0.7s cubic-bezier(0.22, 1, 0.36, 1);
        }

        .envelope-wrapper:not(.opened):hover {
            transform: translateY(-6px) rotateX(4deg);
        }

        .envelope-wrapper.opened {
            cursor: default;
            transform: translateY(118px);
        }

        /* Mặt sau bên trong phong bì */
        .envelope-back {
            position: absolute;
            inset: 0;
            border-radius: 10px;
            background: linear-gradient(160deg, #5e1726 0%, #3d0c17 100%);
            box-shadow: 0 22px 48px rgba(0, 0, 0, 0.55);
            border: 1.5px solid #e5cfa8;
            z-index: 1;
        }

        /* Tờ thư giấy thủ công trượt ra từ bên trong */
        .letter-paper {
            position: absolute;
            left: 5%;
            right: 5%;
            bottom: 8px;
            height: 225px;
            padding: 18px 20px;
            border-radius: 10px;
            background:
                radial-gradient(circle at top right, rgba(212, 163, 115, 0.16), transparent 45%),
                linear-gradient(180deg, #fffdf7 0%, #f6ebda 100%);
            border: 2px solid #d4b88c;
            box-shadow: 0 12px 30px rgba(0, 0, 0, 0.28), inset 0 0 0 5px rgba(255, 255, 255, 0.55);
            z-index: 2;
            overflow-y: auto;
            color: #462c1e;
            transform: translateY(0) scale(0.95);
            opacity: 0.92;
            transition: transform 0.95s cubic-bezier(0.22, 1, 0.36, 1) 0.35s,
                        height 0.75s cubic-bezier(0.22, 1, 0.36, 1) 0.35s,
                        opacity 0.5s ease 0.25s,
                        box-shadow 0.6s ease 0.4s;
            touch-action: pan-y;
            user-select: text;
            -webkit-user-select: text;
        }

        .envelope-wrapper.opened .letter-paper {
            z-index: 6;
            height: min(68vh, 415px);
            transform: translateY(-232px) scale(1.03);
            opacity: 1;
            box-shadow: 0 24px 52px rgba(0, 0, 0, 0.45), inset 0 0 0 5px rgba(255, 255, 255, 0.72);
        }

        /* Viền trang trí Giáng Sinh trên lá thư */
        .letter-border {
            position: relative;
            border: 1.5px dashed rgba(155, 44, 44, 0.48);
            border-radius: 6px;
            padding: 16px 14px;
            min-height: 100%;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        /* Họa tiết góc vàng/đỏ */
        .letter-corner {
            position: absolute;
            width: 14px;
            height: 14px;
            border: 2px solid #c99a45;
            pointer-events: none;
        }
        .letter-corner.tl { top: -2px; left: -2px; border-right: none; border-bottom: none; border-top-left-radius: 5px; }
        .letter-corner.tr { top: -2px; right: -2px; border-left: none; border-bottom: none; border-top-right-radius: 5px; }
        .letter-corner.bl { bottom: -2px; left: -2px; border-right: none; border-top: none; border-bottom-left-radius: 5px; }
        .letter-corner.br { bottom: -2px; right: -2px; border-left: none; border-top: none; border-bottom-right-radius: 5px; }

        .letter-deco-top {
            text-align: center;
            font-size: 1.15rem;
            letter-spacing: 6px;
        }

        .letter-title {
            font-family: 'Dancing Script', cursive;
            font-size: clamp(1.75rem, 5vw, 2.25rem);
            color: #8f1d2c;
            text-align: center;
            line-height: 1.2;
        }

        .letter-body {
            font-family: 'Inter', sans-serif;
            font-size: 0.9rem;
            line-height: 1.65;
            color: #4a3222;
            text-align: left;
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .letter-sign {
            margin-top: auto;
            padding-top: 8px;
            text-align: right;
            font-family: 'Dancing Script', cursive;
            font-size: 1.45rem;
            color: #781c2b;
        }

        .letter-actions {
            display: flex;
            justify-content: center;
            margin-top: 8px;
        }

        .btn-close-letter {
            appearance: none;
            border: 1px solid #6e1a27;
            background: linear-gradient(180deg, #a83244 0%, #7d1d2d 100%);
            color: #fffaf0;
            font-family: 'Inter', sans-serif;
            font-size: 0.82rem;
            font-weight: 600;
            padding: 8px 22px;
            border-radius: 999px;
            cursor: pointer;
            box-shadow: 0 4px 12px rgba(90, 20, 32, 0.35);
            transition: transform 0.2s ease, background 0.2s ease;
        }

        .btn-close-letter:hover {
            transform: translateY(-1px);
            background: linear-gradient(180deg, #bd3a4e 0%, #8f2335 100%);
        }

        /* Mặt trước phong bì (cắt tam giác giấy kraft) */
        .envelope-front {
            position: absolute;
            inset: 0;
            z-index: 3;
            border-radius: 10px;
            pointer-events: none;
            overflow: hidden;
        }

        .envelope-pocket-left {
            position: absolute;
            inset: 0;
            background: linear-gradient(135deg, #efe1c9 0%, #dcc5a0 100%);
            clip-path: polygon(0 0, 52% 52%, 0 100%);
            border-left: 1px solid rgba(130, 95, 62, 0.3);
        }

        .envelope-pocket-right {
            position: absolute;
            inset: 0;
            background: linear-gradient(225deg, #efe1c9 0%, #d9c099 100%);
            clip-path: polygon(100% 0, 48% 52%, 100% 100%);
            border-right: 1px solid rgba(130, 95, 62, 0.3);
        }

        .envelope-pocket-bottom {
            position: absolute;
            inset: 0;
            background: linear-gradient(180deg, #f5ead6 0%, #e1cda9 100%);
            clip-path: polygon(0 100%, 50% 48%, 100% 100%);
            filter: drop-shadow(0 -2px 5px rgba(70, 45, 25, 0.16));
        }

        /* Nắp gập phong bì xoay 3D lên trên */
        .envelope-flap {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 58%;
            z-index: 4;
            transform-origin: top center;
            transform: rotateX(0deg);
            transition: transform 0.72s cubic-bezier(0.35, 0, 0.25, 1), z-index 0.01s linear 0.32s;
            background: linear-gradient(180deg, #8b2030 0%, #681421 100%);
            clip-path: polygon(0 0, 100% 0, 50% 100%);
            border-top-left-radius: 10px;
            border-top-right-radius: 10px;
            filter: drop-shadow(0 6px 8px rgba(0, 0, 0, 0.28));
            pointer-events: none;
        }

        .envelope-wrapper.opened .envelope-flap {
            transform: rotateX(180deg);
            z-index: 1;
        }

        /* Con dấu sáp đỏ (Wax Seal) */
        .wax-seal {
            position: absolute;
            top: 52%;
            left: 50%;
            transform: translate(-50%, -50%);
            z-index: 5;
            width: 62px;
            height: 62px;
            border-radius: 50%;
            border: 2px solid #f2c96b;
            background: radial-gradient(circle at 32% 30%, #d43f4e 0%, #9b1d2c 62%, #69101b 100%);
            box-shadow: 0 6px 16px rgba(0, 0, 0, 0.42), inset 0 2px 5px rgba(255, 215, 190, 0.35);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            color: #fff3d6;
            cursor: pointer;
            transition: transform 0.35s ease, opacity 0.35s ease;
            animation: sealPulse 2.4s ease-in-out infinite;
        }

        .wax-seal:hover {
            transform: translate(-50%, -50%) scale(1.09);
        }

        .envelope-wrapper.opened .wax-seal {
            opacity: 0;
            transform: translate(-50%, -50%) scale(0.4);
            pointer-events: none;
            animation: none;
        }

        @keyframes sealPulse {
            0%, 100% { box-shadow: 0 6px 16px rgba(0, 0, 0, 0.42), 0 0 0 0 rgba(212, 63, 78, 0.45); }
            50% { box-shadow: 0 6px 18px rgba(0, 0, 0, 0.45), 0 0 0 10px rgba(212, 63, 78, 0); }
        }

        @media (max-width: 520px) {
            .ctrl-btn {
                padding: 7px 11px;
                font-size: 0.75rem;
            }
            .envelope-wrapper.opened {
                transform: translateY(105px);
            }
            .envelope-wrapper.opened .letter-paper {
                transform: translateY(-210px) scale(1.02);
                height: min(64vh, 380px);
            }
        }
    </style>
</head>
<body>
    <div id="canvas-container"></div>

    <!-- Rèm sân khấu cắt giấy -->
    <div id="opening-curtain">
        <div class="curtain-panel curtain-left"></div>
        <div class="curtain-panel curtain-right"></div>
    </div>
    <div id="curtain-label" class="curtain-label">Merry Christmas</div>

    <!-- Hộp thoại mở thư giấy thủ công (Papercraft Envelope & Letter) -->
    <div id="letter-modal" aria-hidden="true">
        <div class="envelope-scene">
            <div id="envelope-wrapper" class="envelope-wrapper" role="button" tabindex="0" aria-label="Phong bì thư Giáng Sinh">
                <div class="envelope-back"></div>

                <!-- Tờ thư trượt ra từ trong phong bì -->
                <div class="letter-paper" id="letter-paper">
                    <div class="letter-border">
                        <span class="letter-corner tl"></span>
                        <span class="letter-corner tr"></span>
                        <span class="letter-corner bl"></span>
                        <span class="letter-corner br"></span>
                        <div class="letter-deco-top">🎄 ✦ ❄️ ✦ 🎄</div>
                        <h2 class="letter-title">Gửi bạn thân mến,</h2>
                        <div class="letter-body">
                            <p>Giữa không khí se lạnh của mùa đông và ánh đèn ấm áp từ cây thông giấy nhỏ bé này, mình xin gửi đến bạn một lời chúc Giáng Sinh thật trọn vẹn.</p>
                            <p>Chúc bạn và gia đình luôn dồi dào sức khỏe, thật nhiều niềm vui, bình an trong tâm hồn và mọi ước mơ đều sớm trở thành hiện thực trong năm mới sắp tới.</p>
                            <p>Cảm ơn bạn vì đã luôn ở bên và tạo nên những kỷ niệm đẹp đẽ. Merry Christmas! ✨</p>
                        </div>
                        <div class="letter-sign">Chúc bạn một mùa Giáng Sinh an lành!</div>
                        <div class="letter-actions">
                            <button type="button" id="btn-close-letter" class="btn-close-letter">Đóng thư</button>
                        </div>
                    </div>
                </div>

                <div class="envelope-front">
                    <div class="envelope-pocket-left"></div>
                    <div class="envelope-pocket-right"></div>
                    <div class="envelope-pocket-bottom"></div>
                </div>

                <div class="envelope-flap"></div>

                <button type="button" id="wax-seal" class="wax-seal" aria-label="Chạm vào con dấu sáp để mở thư">❄️</button>
            </div>
            <div id="envelope-hint" class="envelope-hint">Chạm vào con dấu sáp để mở thư</div>
        </div>
    </div>

    <!-- Thanh điều khiển -->
    <div id="ui-bottom">
        <div id="audio-hint">Chạm vào màn hình để bật nhạc nền</div>
        <div id="controls-bar">
            <button id="btn-replay" class="ctrl-btn">
                <span>🔄</span><span>Chạy lại</span>
            </button>
            <button id="btn-audio" class="ctrl-btn">
                <span id="audio-icon">🔇</span><span id="audio-text">Bật nhạc</span>
            </button>
            <button id="btn-letter" class="ctrl-btn btn-letter-accent">
                <span>💌</span><span>Mở thư</span>
            </button>
        </div>
    </div>

    <script>
        /* =====================================================================
           1. HỘP NHẠC JINGLE BELLS (WEB AUDIO API)
           ===================================================================== */
        const musicAudio = new Audio('santa-tell-me.mp4');
        musicAudio.loop = true;
        musicAudio.preload = 'auto';
        musicAudio.volume = 0.75;
        let hasInteracted = false;

        musicAudio.addEventListener('play', updateAudioUI);
        musicAudio.addEventListener('pause', updateAudioUI);
        musicAudio.addEventListener('ended', updateAudioUI);

        async function startMusic() {
            try {
                await musicAudio.play();
                updateAudioUI();
            } catch (error) {
                console.warn('Không thể phát nhạc:', error);
                audioHint.textContent = 'Không phát được nhạc. Hãy mở bằng Chrome và kiểm tra file santa-tell-me.mp4 nằm cùng thư mục.';
                audioHint.classList.remove('hidden');
                updateAudioUI();
            }
        }

        function stopMusic() {
            musicAudio.pause();
            updateAudioUI();
        }

        function toggleMusic() {
            if (musicAudio.paused) startMusic();
            else stopMusic();
        }

        /* =====================================================================
           2. HỆ THỐNG TEXTURE GIẤY THỦ CÔNG (CARDSTOCK & FIBER GRAIN)
           ===================================================================== */
        function createPaperBumpTexture() {
            const canvas = document.createElement('canvas');
            canvas.width = 256;
            canvas.height = 256;
            const ctx = canvas.getContext('2d');
            ctx.fillStyle = '#808080';
            ctx.fillRect(0, 0, 256, 256);

            // Hạt giấy mịn
            const img = ctx.getImageData(0, 0, 256, 256);
            for (let i = 0; i < img.data.length; i += 4) {
                const n = (Math.random() - 0.5) * 34;
                img.data[i] = 128 + n;
                img.data[i + 1] = 128 + n;
                img.data[i + 2] = 128 + n;
                img.data[i + 3] = 255;
            }
            ctx.putImageData(img, 0, 0);

            // Sợi giấy mảnh
            for (let i = 0; i < 160; i++) {
                ctx.strokeStyle = Math.random() > 0.5 ? 'rgba(255,255,255,0.16)' : 'rgba(0,0,0,0.12)';
                ctx.lineWidth = 0.8;
                const x = Math.random() * 256;
                const y = Math.random() * 256;
                const a = Math.random() * Math.PI * 2;
                const len = 8 + Math.random() * 20;
                ctx.beginPath();
                ctx.moveTo(x, y);
                ctx.lineTo(x + Math.cos(a) * len, y + Math.sin(a) * len);
                ctx.stroke();
            }
            const tex = new THREE.CanvasTexture(canvas);
            tex.wrapS = tex.wrapT = THREE.RepeatWrapping;
            tex.repeat.set(2, 2);
            return tex;
        }

        const paperBump = createPaperBumpTexture();

        function paperMat(color, opts = {}) {
            return new THREE.MeshStandardMaterial({
                color,
                roughness: opts.roughness !== undefined ? opts.roughness : 0.9,
                metalness: opts.metalness !== undefined ? opts.metalness : 0.03,
                bumpMap: paperBump,
                bumpScale: opts.bumpScale !== undefined ? opts.bumpScale : 0.04,
                flatShading: opts.flatShading !== undefined ? opts.flatShading : true,
                emissive: opts.emissive || 0x000000,
                emissiveIntensity: opts.emissiveIntensity || 0
            });
        }

        function createGlowTex(c1, c2) {
            const c = document.createElement('canvas');
            c.width = c.height = 128;
            const ctx = c.getContext('2d');
            const g = ctx.createRadialGradient(64, 64, 2, 64, 64, 62);
            g.addColorStop(0, c1);
            g.addColorStop(0.38, c2);
            g.addColorStop(1, 'rgba(0,0,0,0)');
            ctx.fillStyle = g;
            ctx.fillRect(0, 0, 128, 128);
            return new THREE.CanvasTexture(c);
        }

        function createGiftPaperTex(bg, accent, style) {
            const c = document.createElement('canvas');
            c.width = c.height = 256;
            const ctx = c.getContext('2d');
            ctx.fillStyle = bg;
            ctx.fillRect(0, 0, 256, 256);
            ctx.fillStyle = accent;
            ctx.strokeStyle = accent;
            if (style === 'stripes') {
                for (let x = -256; x < 512; x += 38) {
                    ctx.beginPath();
                    ctx.moveTo(x, 0); ctx.lineTo(x + 15, 0);
                    ctx.lineTo(x + 15 - 256, 256); ctx.lineTo(x - 256, 256);
                    ctx.fill();
                }
            } else if (style === 'dots') {
                for (let y = 24; y < 256; y += 44) {
                    for (let x = 24; x < 256; x += 44) {
                        ctx.beginPath();
                        ctx.arc(x + ((y / 44) % 2) * 16, y, 7.5, 0, Math.PI * 2);
                        ctx.fill();
                    }
                }
            } else {
                ctx.lineWidth = 3;
                for (let i = 0; i < 9; i++) {
                    const cx = 36 + (i * 61) % 190;
                    const cy = 36 + (i * 77) % 190;
                    ctx.save();
                    ctx.translate(cx, cy);
                    for (let a = 0; a < 6; a++) {
                        ctx.beginPath(); ctx.moveTo(0, 0); ctx.lineTo(0, -13); ctx.stroke();
                        ctx.rotate(Math.PI / 3);
                    }
                    ctx.restore();
                }
            }
            return new THREE.CanvasTexture(c);
        }

        function createBannerTextTex() {
            const c = document.createElement('canvas');
            c.width = 1024;
            c.height = 280;
            const ctx = c.getContext('2d');
            ctx.clearRect(0, 0, 1024, 280);
            ctx.font = '700 124px "Dancing Script", cursive';
            ctx.textAlign = 'center';
            ctx.textBaseline = 'middle';
            ctx.shadowColor = 'rgba(255, 198, 128, 0.85)';
            ctx.shadowBlur = 26;
            ctx.fillStyle = '#fffaf0';
            ctx.fillText('Merry Christmas', 512, 140);
            return new THREE.CanvasTexture(c);
        }

        /* Texture bông tuyết trắng dán hông xe trượt tuyết */
        function createSnowflakeDecalTex() {
            const c = document.createElement('canvas');
            c.width = c.height = 128;
            const ctx = c.getContext('2d');
            ctx.clearRect(0, 0, 128, 128);
            ctx.translate(64, 64);
            ctx.strokeStyle = '#fffaf0';
            ctx.lineWidth = 4.5;
            ctx.lineCap = 'round';
            for (let i = 0; i < 6; i++) {
                ctx.beginPath();
                ctx.moveTo(0, 0);
                ctx.lineTo(0, -44);
                ctx.stroke();

                ctx.beginPath();
                ctx.moveTo(0, -24);
                ctx.lineTo(-10, -34);
                ctx.moveTo(0, -24);
                ctx.lineTo(10, -34);
                ctx.stroke();

                ctx.rotate(Math.PI / 3);
            }
            return new THREE.CanvasTexture(c);
        }
        const snowflakeTex = createSnowflakeDecalTex();

        /* =====================================================================
           3. KHỞI TẠO CẢNH 3D PAPERCRAFT DIORAMA
           ===================================================================== */
        const container = document.getElementById('canvas-container');
        const scene = new THREE.Scene();
        scene.background = new THREE.Color(0x191229);
        scene.fog = new THREE.FogExp2(0x1e1530, 0.015);

        const camera = new THREE.PerspectiveCamera(44, window.innerWidth / window.innerHeight, 0.1, 180);
        const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
        renderer.setSize(window.innerWidth, window.innerHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 1.1;
        container.appendChild(renderer.domElement);

        // Ánh sáng ấm kiểu hộp đèn giấy (Paper Lightbox)
        const ambient = new THREE.AmbientLight(0xffedd8, 0.62);
        scene.add(ambient);

        const hemi = new THREE.HemisphereLight(0xb8c8ff, 0x5c3a2e, 0.58);
        scene.add(hemi);

        const keyLight = new THREE.DirectionalLight(0xffe7c2, 1.08);
        keyLight.position.set(12, 22, 14);
        keyLight.castShadow = true;
        keyLight.shadow.mapSize.set(1024, 1024);
        keyLight.shadow.camera.near = 2;
        keyLight.shadow.camera.far = 55;
        const d = 16;
        keyLight.shadow.camera.left = -d;
        keyLight.shadow.camera.right = d;
        keyLight.shadow.camera.top = d;
        keyLight.shadow.camera.bottom = -d;
        keyLight.shadow.bias = -0.001;
        scene.add(keyLight);

        const rimLight = new THREE.DirectionalLight(0xffb4c8, 0.52);
        rimLight.position.set(-14, 10, -12);
        scene.add(rimLight);

        const dioramaGlow = new THREE.PointLight(0xffcf88, 1.5, 22);
        dioramaGlow.position.set(0, 6.2, 2.2);
        scene.add(dioramaGlow);

        const diorama = new THREE.Group();
        scene.add(diorama);

        /* Đế sa bàn giấy kraft & các lớp tuyết lượn sóng */
        const baseWood = new THREE.Mesh(
            new THREE.CylinderGeometry(11.6, 12.1, 1.25, 36),
            paperMat(0xa67c52, { roughness: 0.92, bumpScale: 0.06 })
        );
        baseWood.position.y = -0.68;
        baseWood.receiveShadow = true;
        diorama.add(baseWood);

        const baseRim = new THREE.Mesh(
            new THREE.CylinderGeometry(11.85, 11.85, 0.22, 36),
            paperMat(0xe8d5b7, { roughness: 0.9 })
        );
        baseRim.position.y = -0.08;
        diorama.add(baseRim);

        // 2 tầng tuyết cắt giấy trắng kem
        const snowBase1 = new THREE.Mesh(
            new THREE.CylinderGeometry(11.1, 11.3, 0.34, 28),
            paperMat(0xf4efe6, { roughness: 0.94 })
        );
        snowBase1.position.y = 0.08;
        snowBase1.receiveShadow = true;
        diorama.add(snowBase1);

        const snowBase2 = new THREE.Mesh(
            new THREE.CylinderGeometry(7.2, 7.8, 0.38, 18),
            paperMat(0xfffaf2, { roughness: 0.94 })
        );
        snowBase2.position.y = 0.24;
        snowBase2.receiveShadow = true;
        diorama.add(snowBase2);

        /* Vòm trời giấy nhiều lớp phía sau (phóng to và lùi ra xa để không chạm đường bay) */
        const archColors = [
            { r: 17.5, z: -15.4, col: 0x1b2244 },
            { r: 15.6, z: -14.1, col: 0x263363 },
            { r: 13.8, z: -12.8, col: 0x6b4560 } // Chân trời hồng bụi
        ];
        archColors.forEach((a) => {
            const shape = new THREE.Shape();
            shape.absarc(0, 0, a.r, 0, Math.PI, false);
            shape.lineTo(-a.r, -0.5);
            shape.lineTo(a.r, -0.5);
            shape.closePath();
            const geo = new THREE.ExtrudeGeometry(shape, { depth: 0.28, bevelEnabled: false });
            const arch = new THREE.Mesh(geo, paperMat(a.col, { roughness: 0.95, flatShading: false }));
            arch.position.set(0, 0.1, a.z);
            arch.receiveShadow = true;
            diorama.add(arch);
        });

        // Các ngôi sao giấy vàng treo trên sợi chỉ mảnh
        const starShapeSmall = new THREE.Shape();
        for (let i = 0; i < 10; i++) {
            const r = i % 2 === 0 ? 0.38 : 0.16;
            const ang = (i / 10) * Math.PI * 2 - Math.PI / 2;
            const x = Math.cos(ang) * r, y = Math.sin(ang) * r;
            if (i === 0) starShapeSmall.moveTo(x, y);
            else starShapeSmall.lineTo(x, y);
        }
        starShapeSmall.closePath();
        const smallStarGeo = new THREE.ExtrudeGeometry(starShapeSmall, { depth: 0.08, bevelEnabled: false });
        const threadMat = new THREE.LineBasicMaterial({ color: 0xe8d8c0, transparent: true, opacity: 0.45 });
        const hangingStars = [];
        for (let i = 0; i < 9; i++) {
            const x = (i - 4) * 2.85 + (Math.random() - 0.5) * 0.8;
            const y = 8.4 + Math.random() * 3.8;
            const z = -11.4 - Math.random() * 2.0;
            const st = new THREE.Mesh(smallStarGeo, paperMat(0xf7d070, { emissive: 0xffc857, emissiveIntensity: 0.35, roughness: 0.45, metalness: 0.35 }));
            st.position.set(x, y, z);
            st.scale.setScalar(1.35);
            diorama.add(st);
            hangingStars.push({ mesh: st, baseY: y, phase: Math.random() * Math.PI * 2 });

            const line = new THREE.Line(new THREE.BufferGeometry().setFromPoints([
                new THREE.Vector3(x, y + 0.3, z),
                new THREE.Vector3(x, 16.5, z)
            ]), threadMat);
            diorama.add(line);
        }

        // Mặt trăng lưỡi liềm cắt giấy
        const moonShape = new THREE.Shape();
        moonShape.absarc(0, 0, 1.35, 0.25 * Math.PI, 1.75 * Math.PI, false);
        moonShape.absarc(0.45, 0.15, 1.05, 1.65 * Math.PI, 0.35 * Math.PI, true);
        moonShape.closePath();
        const moon = new THREE.Mesh(
            new THREE.ExtrudeGeometry(moonShape, { depth: 0.14, bevelEnabled: false }),
            paperMat(0xfff1c9, { emissive: 0xffdf91, emissiveIntensity: 0.35, roughness: 0.85 })
        );
        moon.position.set(-8.2, 11.4, -11.8);
        moon.scale.setScalar(1.4);
        diorama.add(moon);

        /* =====================================================================
           4. CÂY THÔNG NOEL ORIGAMI / CẮT GIẤY NHIỀU TẦNG
           ===================================================================== */
        const treeGroup = new THREE.Group();
        diorama.add(treeGroup);

        // Thân cây giấy kraft gợn sóng
        const trunk = new THREE.Mesh(
            new THREE.CylinderGeometry(0.55, 0.82, 2.3, 9),
            paperMat(0x8c5a38, { roughness: 0.94 })
        );
        trunk.position.y = 1.25;
        trunk.castShadow = true;
        treeGroup.add(trunk);

        const treeTiers = [];
        const treeOrnaments = [];

        // 7 tầng giấy cắt hình ngôi sao xếp chồng
        const tierPalette = [0x1e4d3b, 0x2b6e52, 0x1d523d, 0x3b8464, 0xf2eee6, 0x2b6e52, 0x3f8f6b];
        for (let t = 0; t < 7; t++) {
            const p = t / 6;
            const rOuter = 4.15 - p * 3.05;
            const rInner = rOuter * 0.62;
            const points = 10;
            const shape = new THREE.Shape();
            for (let i = 0; i < points * 2; i++) {
                const r = i % 2 === 0 ? rOuter : rInner;
                const a = (i / (points * 2)) * Math.PI * 2;
                const x = Math.cos(a) * r, y = Math.sin(a) * r;
                if (i === 0) shape.moveTo(x, y);
                else shape.lineTo(x, y);
            }
            shape.closePath();

            const tierPivot = new THREE.Group();
            tierPivot.position.y = 2.0 + t * 1.15;
            tierPivot.rotation.y = t * 0.34;
            treeGroup.add(tierPivot);

            const geo = new THREE.ExtrudeGeometry(shape, { depth: 0.42, bevelEnabled: true, bevelThickness: 0.08, bevelSize: 0.06, bevelSegments: 1 });
            geo.rotateX(Math.PI / 2);
            const tier = new THREE.Mesh(geo, paperMat(tierPalette[t], { roughness: 0.92 }));
            tier.castShadow = true;
            tier.receiveShadow = true;
            tierPivot.add(tier);

            const cone = new THREE.Mesh(
                new THREE.ConeGeometry(rOuter * 0.78, 1.35, 8),
                paperMat(tierPalette[t], { roughness: 0.9 })
            );
            cone.position.y = 0.45;
            cone.rotation.y = -t * 0.09;
            cone.castShadow = true;
            tierPivot.add(cone);

            treeTiers.push({
                pivot: tierPivot,
                baseRotY: t * 0.34,
                appearAt: 2.65 + t * 0.32
            });
        }

        // Quả châu giấy pastel & vàng kim
        const baubleColors = [0xd9534f, 0xf0c259, 0x5bc0be, 0xe8a598, 0xfff3e2];
        const baubleGeo = new THREE.IcosahedronGeometry(0.24, 0);
        for (let i = 0; i < 42; i++) {
            const u = 0.08 + Math.random() * 0.78;
            const y = 2.1 + u * 6.8;
            const r = (1 - u) * 3.6 + 0.3;
            const a = Math.random() * Math.PI * 2;
            const col = baubleColors[i % baubleColors.length];
            const b = new THREE.Mesh(baubleGeo, paperMat(col, { roughness: col === 0xf0c259 ? 0.42 : 0.86, metalness: col === 0xf0c259 ? 0.45 : 0.05 }));
            b.position.set(Math.cos(a) * r, y, Math.sin(a) * r);
            b.castShadow = true;
            b.scale.setScalar(0.001);
            b.visible = false;
            treeGroup.add(b);
            treeOrnaments.push({
                obj: b,
                targetScale: 1,
                appearAt: 4.75 + u * 0.65
            });
        }

        // Dây đèn LED ấm lấp lánh qua lỗ giấy
        const ledTex = createGlowTex('rgba(255,248,220,1)', 'rgba(255,205,110,0.45)');
        const ledSprites = [];
        for (let i = 0; i < 52; i++) {
            const u = i / 51;
            const y = 2.0 + u * 7.2;
            const r = (1 - u) * 3.75 + 0.25;
            const a = u * Math.PI * 10;
            const sp = new THREE.Sprite(new THREE.SpriteMaterial({
                map: ledTex,
                color: i % 3 === 0 ? 0xffd166 : (i % 3 === 1 ? 0xff9f9f : 0xfff4d6),
                transparent: true,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            }));
            sp.position.set(Math.cos(a) * r, y, Math.sin(a) * r);
            sp.scale.set(0.001, 0.001, 1);
            sp.visible = false;
            treeGroup.add(sp);
            ledSprites.push({
                sp,
                phase: Math.random() * Math.PI * 2,
                speed: 2.0 + Math.random() * 2.5,
                appearAt: 4.8 + u * 0.65
            });
        }

        // Ngôi sao 3D vàng kim Origami trên đỉnh
        const topStarGeo = new THREE.ExtrudeGeometry(starShapeSmall, { depth: 0.22, bevelEnabled: true, bevelThickness: 0.08, bevelSize: 0.05, bevelSegments: 1 });
        topStarGeo.scale(2.8, 2.8, 1);
        topStarGeo.center();
        const topStar = new THREE.Mesh(
            topStarGeo,
            paperMat(0xf7cf68, { emissive: 0xffb703, emissiveIntensity: 0.75, roughness: 0.35, metalness: 0.65 })
        );
        topStar.position.y = 10.6;
        topStar.scale.setScalar(0.001);
        topStar.visible = false;
        treeGroup.add(topStar);

        function springProgress(t, start, duration = 0.65) {
            if (t <= start) return 0;
            const x = Math.min(1, (t - start) / duration);
            if (x >= 1) return 1;
            const decay = Math.exp(-6.2 * x);
            return 1 - decay * Math.cos(x * Math.PI * 2.2);
        }

        function resetStoryState() {
            trunk.scale.set(0.01, 0.001, 0.01);
            trunk.position.y = 0.12;
            trunk.visible = false;

            treeTiers.forEach(tier => {
                tier.pivot.scale.set(0.001, 0.001, 0.001);
                tier.pivot.visible = false;
            });

            treeOrnaments.forEach(orn => {
                orn.obj.scale.setScalar(0.001);
                orn.obj.visible = false;
            });

            ledSprites.forEach(led => {
                led.sp.scale.set(0.001, 0.001, 1);
                led.sp.visible = false;
            });

            topStar.scale.setScalar(0.001);
            topStar.visible = false;

            gifts.forEach(g => {
                g.position.set(g.userData.homeX, g.userData.dropStartY, g.userData.homeZ);
                g.rotation.set(0.18, g.userData.baseRotY, -0.15);
                g.visible = false;
            });

            sleighRig.visible = false;
            for (let i = 0; i < trailCount; i++) {
                trailLife[i] = 0;
                trailPos[i * 3 + 1] = -99;
            }
            trailGeo.attributes.position.needsUpdate = true;
        }

        /* 5. Biểu ngữ giấy cắt "Merry Christmas" nổi bật phía sau cây */
        const banner = new THREE.Sprite(new THREE.SpriteMaterial({
            map: createBannerTextTex(),
            transparent: true,
            depthWrite: false
        }));
        banner.position.set(0, 10.6, -10.8);
        banner.scale.set(16.8, 4.5, 1);
        diorama.add(banner);

        /* 6. Hộp quà giấy thủ công quanh gốc cây */
        const gifts = [];
        const giftDefs = [
            { w: 1.35, h: 1.15, d: 1.35, bg: '#c94c4c', ac: '#f5e1a4', st: 'stripes', r: 3.1, a: 0.3 },
            { w: 1.15, h: 1.45, d: 1.15, bg: '#3e6b89', ac: '#fff8ec', st: 'snowflake', r: 3.6, a: 1.15 },
            { w: 1.5, h: 1.0, d: 1.2, bg: '#5a8f69', ac: '#f7d070', st: 'dots', r: 3.3, a: 2.1 },
            { w: 1.2, h: 1.1, d: 1.2, bg: '#b5835a', ac: '#fff5e4', st: 'stripes', r: 3.8, a: 3.05 },
            { w: 1.3, h: 1.35, d: 1.0, bg: '#d47c8e', ac: '#ffe8d6', st: 'dots', r: 3.2, a: 4.1 },
            { w: 1.45, h: 1.05, d: 1.4, bg: '#e3b04b', ac: '#8f3a3a', st: 'snowflake', r: 3.6, a: 5.2 }
        ];
        giftDefs.forEach((cfg, idx) => {
            const g = new THREE.Group();
            const mat = new THREE.MeshStandardMaterial({
                map: createGiftPaperTex(cfg.bg, cfg.ac, cfg.st),
                bumpMap: paperBump,
                bumpScale: 0.03,
                roughness: 0.9
            });
            const box = new THREE.Mesh(new THREE.BoxGeometry(cfg.w, cfg.h, cfg.d), mat);
            box.position.y = cfg.h / 2;
            box.castShadow = true;
            box.receiveShadow = true;
            g.add(box);

            const rMat = paperMat(cfg.ac, { roughness: 0.8 });
            const r1 = new THREE.Mesh(new THREE.BoxGeometry(cfg.w + 0.05, cfg.h + 0.05, 0.16), rMat);
            r1.position.y = cfg.h / 2;
            g.add(r1);
            const r2 = new THREE.Mesh(new THREE.BoxGeometry(0.16, cfg.h + 0.05, cfg.d + 0.05), rMat);
            r2.position.y = cfg.h / 2;
            g.add(r2);

            const bowGroup = new THREE.Group();
            bowGroup.position.y = cfg.h;
            const bowL = new THREE.Mesh(new THREE.ConeGeometry(0.2, 0.34, 4), rMat);
            bowL.position.set(-0.18, 0.14, 0);
            bowL.rotation.z = 1.1;
            bowGroup.add(bowL);
            const bowR = bowL.clone();
            bowR.position.x = 0.18;
            bowR.rotation.z = -1.1;
            bowGroup.add(bowR);
            g.add(bowGroup);

            const homeX = Math.cos(cfg.a) * cfg.r;
            const homeZ = Math.sin(cfg.a) * cfg.r;
            const baseRotY = (idx * 0.95) % (Math.PI * 2);
            g.userData = {
                homeX,
                homeY: 0.42,
                homeZ,
                dropStartY: 11.5 + idx * 1.1,
                dropStartAt: 5.65 + idx * 0.26,
                baseRotY,
                bowGroup
            };
            g.position.set(homeX, g.userData.dropStartY, homeZ);
            g.rotation.y = baseRotY;
            g.visible = false;
            diorama.add(g);
            gifts.push(g);
        });

        /* =====================================================================
           7. ĐÀN TUẦN LỘC CHIBI, XE TRƯỢT TUYẾT CẮT GIẤY & ÔNG GIÀ NOEL CHIBI
           ===================================================================== */
        const sleighRig = new THREE.Group();
        sleighRig.visible = false;
        diorama.add(sleighRig);

        // Vật liệu chung cho phong cách Chibi Papercraft
        const eyeBlackMat = new THREE.MeshStandardMaterial({ color: 0x1b1210, roughness: 0.22, metalness: 0.1 });
        const eyeGlintMat = new THREE.MeshBasicMaterial({ color: 0xffffff });
        const blushMat = new THREE.MeshStandardMaterial({ color: 0xf4978e, roughness: 0.85, flatShading: true });
        const whiteFurMat = paperMat(0xfffaf2, { roughness: 0.95, bumpScale: 0.05 });
        const redSuitMat = paperMat(0xc93b3b, { roughness: 0.88, bumpScale: 0.04 });
        const goldTrimMat = paperMat(0xecc268, { roughness: 0.42, metalness: 0.48 });

        /* --- Tuần lộc Chibi (đầu to, mắt tròn long lanh, vòng cổ đỏ) --- */
        function createChibiReindeer(isRudolph) {
            const deer = new THREE.Group();
            const brown = paperMat(0xab774f, { roughness: 0.9 });
            const bellyCream = paperMat(0xedd8bc, { roughness: 0.92 });
            const darkHoof = paperMat(0x4a2f1d, { roughness: 0.85 });

            // Thân nhỏ tròn xinh
            const body = new THREE.Mesh(new THREE.BoxGeometry(0.46, 0.38, 0.72), brown);
            body.position.set(0, 0.46, 0);
            body.castShadow = true;
            deer.add(body);

            // Bụng kem
            const belly = new THREE.Mesh(new THREE.BoxGeometry(0.4, 0.22, 0.56), bellyCream);
            belly.position.set(0, 0.34, 0.02);
            deer.add(belly);

            // Đuôi nhỏ
            const tail = new THREE.Mesh(new THREE.ConeGeometry(0.1, 0.2, 5), bellyCream);
            tail.position.set(0, 0.58, -0.4);
            tail.rotation.x = -0.6;
            deer.add(tail);

            // Vòng cổ đỏ nổi bật + chuông vàng nhỏ
            const collar = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.22, 0.1, 10), redSuitMat);
            collar.position.set(0, 0.65, 0.24);
            collar.rotation.x = 0.25;
            deer.add(collar);

            const bell = new THREE.Mesh(new THREE.SphereGeometry(0.055, 8, 8), goldTrimMat);
            bell.position.set(0, 0.62, 0.44);
            deer.add(bell);

            // ĐẦU TO TỶ LỆ CHIBI
            const headGroup = new THREE.Group();
            headGroup.position.set(0, 0.92, 0.34);
            deer.add(headGroup);

            const head = new THREE.Mesh(new THREE.DodecahedronGeometry(0.32, 1), brown);
            head.scale.set(1.06, 0.95, 1.0);
            head.castShadow = true;
            headGroup.add(head);

            // Mõm tròn màu kem
            const snout = new THREE.Mesh(new THREE.DodecahedronGeometry(0.16, 1), bellyCream);
            snout.position.set(0, -0.07, 0.27);
            snout.scale.set(1.15, 0.85, 0.8);
            headGroup.add(snout);

            // Mũi (đỏ phát sáng cho Rudolph)
            const nose = new THREE.Mesh(
                new THREE.SphereGeometry(isRudolph ? 0.085 : 0.06, 10, 10),
                isRudolph
                    ? new THREE.MeshStandardMaterial({ color: 0xff334b, emissive: 0xff1f3d, emissiveIntensity: 0.9, roughness: 0.3 })
                    : darkHoof
            );
            nose.position.set(0, -0.04, 0.4);
            headGroup.add(nose);

            // Mắt tròn đen long lanh + điểm sáng trắng
            for (const s of [-1, 1]) {
                const eye = new THREE.Mesh(new THREE.SphereGeometry(0.075, 10, 10), eyeBlackMat);
                eye.position.set(0.145 * s, 0.05, 0.275);
                eye.scale.set(0.92, 1.08, 0.55);
                headGroup.add(eye);

                const glint = new THREE.Mesh(new THREE.SphereGeometry(0.025, 6, 6), eyeGlintMat);
                glint.position.set(0.13 * s + 0.015, 0.08, 0.31);
                headGroup.add(glint);

                // Má hồng xinh xắn
                const cheek = new THREE.Mesh(new THREE.CylinderGeometry(0.055, 0.055, 0.02, 8), blushMat);
                cheek.rotation.x = Math.PI / 2;
                cheek.position.set(0.18 * s, -0.06, 0.26);
                headGroup.add(cheek);

                // Tai vểnh
                const ear = new THREE.Mesh(new THREE.ConeGeometry(0.09, 0.22, 5), brown);
                ear.position.set(0.28 * s, 0.14, -0.02);
                ear.rotation.z = -0.85 * s;
                ear.rotation.x = -0.2;
                headGroup.add(ear);

                // Sừng nâu cắt giấy phân nhánh
                const antGroup = new THREE.Group();
                antGroup.position.set(0.14 * s, 0.26, -0.04);
                antGroup.rotation.z = -0.35 * s;
                const mainBranch = new THREE.Mesh(new THREE.BoxGeometry(0.045, 0.34, 0.045), darkHoof);
                mainBranch.position.y = 0.16;
                antGroup.add(mainBranch);
                const subBranch = new THREE.Mesh(new THREE.BoxGeometry(0.035, 0.16, 0.035), darkHoof);
                subBranch.position.set(0.06 * s, 0.2, 0.02);
                subBranch.rotation.z = -0.7 * s;
                antGroup.add(subBranch);
                headGroup.add(antGroup);
            }

            // 4 chân nhỏ dễ thương
            const legs = [];
            for (const lx of [-0.14, 0.14]) {
                for (const lz of [-0.22, 0.22]) {
                    const legGroup = new THREE.Group();
                    legGroup.position.set(lx, 0.3, lz);
                    const leg = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.28, 0.1), brown);
                    leg.position.y = -0.14;
                    legGroup.add(leg);
                    const hoof = new THREE.Mesh(new THREE.BoxGeometry(0.11, 0.08, 0.11), darkHoof);
                    hoof.position.y = -0.28;
                    legGroup.add(hoof);
                    deer.add(legGroup);
                    legs.push(legGroup);
                }
            }
            deer.userData.legs = legs;
            return deer;
        }

        const reindeers = [];
        for (let i = 0; i < 4; i++) {
            const dMesh = createChibiReindeer(i === 0);
            dMesh.position.set(i % 2 === 0 ? -0.58 : 0.58, 0, i < 2 ? 3.05 : 1.72);
            sleighRig.add(dMesh);
            reindeers.push(dMesh);
        }

        /* --- Xe trượt tuyết cắt giấy đỏ viền vàng uốn lượn + họa tiết bông tuyết --- */
        const sleigh = new THREE.Group();
        sleigh.position.set(0, 0, -0.45);
        sleighRig.add(sleigh);

        // Thân xe trượt uốn lượn (ExtrudeGeometry)
        const sideShape = new THREE.Shape();
        sideShape.moveTo(-0.98, 0.24);
        sideShape.lineTo(0.82, 0.24);
        sideShape.quadraticCurveTo(1.06, 0.24, 1.04, 0.62);
        sideShape.quadraticCurveTo(0.95, 0.88, 0.62, 0.84);
        sideShape.quadraticCurveTo(0.32, 0.78, 0.16, 0.58);
        sideShape.lineTo(-0.34, 0.58);
        sideShape.quadraticCurveTo(-0.56, 1.06, -0.96, 1.12);
        sideShape.quadraticCurveTo(-1.14, 1.12, -1.04, 0.62);
        sideShape.closePath();

        const sideGeo = new THREE.ExtrudeGeometry(sideShape, { depth: 0.12, bevelEnabled: true, bevelThickness: 0.02, bevelSize: 0.02, bevelSegments: 1 });
        sideGeo.rotateY(Math.PI / 2);

        const snowflakeDecalMat = new THREE.MeshBasicMaterial({ map: snowflakeTex, transparent: true, depthWrite: false });

        for (const sx of [-0.62, 0.5]) {
            const panel = new THREE.Mesh(sideGeo, redSuitMat);
            panel.position.x = sx;
            panel.castShadow = true;
            sleigh.add(panel);

            // Họa tiết bông tuyết trắng dán hai bên hông xe
            const flake = new THREE.Mesh(new THREE.PlaneGeometry(0.46, 0.46), snowflakeDecalMat);
            flake.position.set(sx < 0 ? sx - 0.03 : sx + 0.15, 0.58, -0.25);
            flake.rotation.y = sx < 0 ? -Math.PI / 2 : Math.PI / 2;
            sleigh.add(flake);

            // Viền vàng thanh mảnh dọc mép trên
            const trimPts = [
                new THREE.Vector3(sx + 0.06, 1.1, -0.94),
                new THREE.Vector3(sx + 0.06, 0.92, -0.58),
                new THREE.Vector3(sx + 0.06, 0.6, -0.34),
                new THREE.Vector3(sx + 0.06, 0.6, 0.16),
                new THREE.Vector3(sx + 0.06, 0.85, 0.62),
                new THREE.Vector3(sx + 0.06, 0.72, 0.96)
            ];
            const trimCurve = new THREE.CatmullRomCurve3(trimPts);
            const trimMesh = new THREE.Mesh(new THREE.TubeGeometry(trimCurve, 20, 0.038, 6, false), goldTrimMat);
            sleigh.add(trimMesh);
        }

        // Đáy xe & lưng tựa
        const sledFloor = new THREE.Mesh(new THREE.BoxGeometry(1.16, 0.14, 1.65), redSuitMat);
        sledFloor.position.set(0, 0.28, 0.0);
        sleigh.add(sledFloor);

        const sledBack = new THREE.Mesh(new THREE.BoxGeometry(1.16, 0.75, 0.14), redSuitMat);
        sledBack.position.set(0, 0.68, -0.82);
        sledBack.rotation.x = -0.2;
        sleigh.add(sledBack);

        // Thanh trượt vàng uốn cong phía dưới
        for (const sx of [-0.56, 0.56]) {
            const rCurve = new THREE.CatmullRomCurve3([
                new THREE.Vector3(sx, 0.08, -1.08),
                new THREE.Vector3(sx, 0.08, 0.85),
                new THREE.Vector3(sx, 0.22, 1.16),
                new THREE.Vector3(sx, 0.42, 1.1)
            ]);
            const runner = new THREE.Mesh(new THREE.TubeGeometry(rCurve, 20, 0.045, 8, false), goldTrimMat);
            sleigh.add(runner);

            // Cột đỡ thanh trượt
            for (const sz of [-0.52, 0.48]) {
                const strut = new THREE.Mesh(new THREE.CylinderGeometry(0.03, 0.03, 0.22, 6), goldTrimMat);
                strut.position.set(sx, 0.18, sz);
                sleigh.add(strut);
            }
        }

        // Chồng hộp quà nhỏ nhiều màu sắc phía sau Ông già Noel
        const cargoColors = [
            { w: 0.42, h: 0.42, d: 0.42, c: 0xf0c259, r: 0xc94c4c, x: -0.24, y: 0.56, z: -0.45 },
            { w: 0.36, h: 0.48, d: 0.36, c: 0x3e6b89, r: 0xfff3e2, x: 0.24, y: 0.59, z: -0.42 },
            { w: 0.38, h: 0.32, d: 0.38, c: 0x5a8f69, r: 0xf7d070, x: -0.02, y: 0.94, z: -0.48 }
        ];
        cargoColors.forEach(cg => {
            const gBox = new THREE.Mesh(new THREE.BoxGeometry(cg.w, cg.h, cg.d), paperMat(cg.c));
            gBox.position.set(cg.x, cg.y, cg.z);
            gBox.rotation.y = Math.random() * 0.6;
            sleigh.add(gBox);
            const gRib = new THREE.Mesh(new THREE.BoxGeometry(cg.w + 0.03, cg.h + 0.03, 0.07), paperMat(cg.r));
            gRib.position.copy(gBox.position);
            gRib.rotation.copy(gBox.rotation);
            sleigh.add(gRib);
        });

        /* --- ÔNG GIÀ NOEL CHIBI CẮT GIẤY (tỷ lệ đầu to hơn thân, mắt long lanh, râu xù) --- */
        const santaGroup = new THREE.Group();
        santaGroup.position.set(0, 0.36, 0.28);
        sleigh.add(santaGroup);

        const skinMat = paperMat(0xfcd9c4, { roughness: 0.9 });
        const nosePeachMat = paperMat(0xf0927b, { roughness: 0.85 });
        const beltBlackMat = paperMat(0x2a2120, { roughness: 0.8 });

        // Thân áo đỏ tròn nhỏ (tỷ lệ chibi)
        const torso = new THREE.Mesh(new THREE.CylinderGeometry(0.32, 0.42, 0.56, 12), redSuitMat);
        torso.position.y = 0.28;
        torso.castShadow = true;
        santaGroup.add(torso);

        // Viền lông trắng dọc gấu áo & cổ áo
        const hemTrim = new THREE.Mesh(new THREE.TorusGeometry(0.41, 0.075, 8, 16), whiteFurMat);
        hemTrim.rotation.x = Math.PI / 2;
        hemTrim.position.y = 0.06;
        santaGroup.add(hemTrim);

        // Thắt lưng đen & khóa vàng vuông
        const belt = new THREE.Mesh(new THREE.CylinderGeometry(0.375, 0.39, 0.12, 14), beltBlackMat);
        belt.position.y = 0.22;
        santaGroup.add(belt);

        const buckle = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.16, 0.06), goldTrimMat);
        buckle.position.set(0, 0.22, 0.38);
        santaGroup.add(buckle);

        const buckleInner = new THREE.Mesh(new THREE.BoxGeometry(0.09, 0.08, 0.07), beltBlackMat);
        buckleInner.position.set(0, 0.22, 0.385);
        santaGroup.add(buckleInner);

        // Hai ủng đen nhỏ xinh
        for (const sx of [-0.18, 0.18]) {
            const boot = new THREE.Mesh(new THREE.BoxGeometry(0.18, 0.15, 0.26), beltBlackMat);
            boot.position.set(sx, 0.08, 0.32);
            santaGroup.add(boot);
        }

        // Hai cánh tay giơ lên vẫy chào vui vẻ
        const santaArms = [];
        for (const s of [-1, 1]) {
            const armPivot = new THREE.Group();
            armPivot.position.set(0.34 * s, 0.48, 0.05);
            armPivot.rotation.z = s === 1 ? -0.95 : 0.72; // Tay phải vẫy cao hơn
            armPivot.rotation.x = -0.35;

            const sleeve = new THREE.Mesh(new THREE.CylinderGeometry(0.11, 0.12, 0.34, 8), redSuitMat);
            sleeve.position.y = 0.16;
            armPivot.add(sleeve);

            const cuff = new THREE.Mesh(new THREE.TorusGeometry(0.11, 0.045, 8, 12), whiteFurMat);
            cuff.rotation.x = Math.PI / 2;
            cuff.position.y = 0.32;
            armPivot.add(cuff);

            const mitten = new THREE.Mesh(new THREE.SphereGeometry(0.115, 10, 10), redSuitMat);
            mitten.position.y = 0.4;
            armPivot.add(mitten);

            santaGroup.add(armPivot);
            santaArms.push(armPivot);
        }

        // ĐẦU TRÒN TO TỶ LỆ CHIBI
        const headGroup = new THREE.Group();
        headGroup.position.set(0, 0.94, 0.05);
        santaGroup.add(headGroup);

        const head = new THREE.Mesh(new THREE.DodecahedronGeometry(0.46, 1), skinMat);
        head.scale.set(1.04, 0.94, 0.98);
        head.castShadow = true;
        headGroup.add(head);

        // Tai tròn hai bên
        for (const s of [-1, 1]) {
            const ear = new THREE.Mesh(new THREE.SphereGeometry(0.11, 8, 8), skinMat);
            ear.position.set(0.45 * s, -0.02, -0.02);
            headGroup.add(ear);
        }

        // Mắt tròn đen long lanh + điểm sáng trắng
        for (const s of [-1, 1]) {
            const eye = new THREE.Mesh(new THREE.SphereGeometry(0.085, 10, 10), eyeBlackMat);
            eye.position.set(0.17 * s, 0.05, 0.415);
            eye.scale.set(0.95, 1.1, 0.55);
            headGroup.add(eye);

            const glint = new THREE.Mesh(new THREE.SphereGeometry(0.03, 6, 6), eyeGlintMat);
            glint.position.set(0.155 * s + 0.02, 0.09, 0.46);
            headGroup.add(glint);

            // Lông mày trắng nhỏ xinh
            const brow = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.045, 0.045), whiteFurMat);
            brow.position.set(0.17 * s, 0.18, 0.42);
            brow.rotation.z = -0.15 * s;
            headGroup.add(brow);

            // Má hồng phúng phính
            const cheek = new THREE.Mesh(new THREE.CylinderGeometry(0.09, 0.09, 0.025, 10), blushMat);
            cheek.rotation.x = Math.PI / 2;
            cheek.position.set(0.26 * s, -0.09, 0.39);
            headGroup.add(cheek);
        }

        // Mũi tròn màu hồng cam đáng yêu
        const santaNose = new THREE.Mesh(new THREE.SphereGeometry(0.085, 10, 10), nosePeachMat);
        santaNose.position.set(0, -0.05, 0.47);
        headGroup.add(santaNose);

        // Miệng cười tươi
        const smile = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.06, 0.04), paperMat(0x8c2323));
        smile.position.set(0, -0.18, 0.44);
        headGroup.add(smile);

        // Hàng ria mép trắng cong vểnh
        for (const s of [-1, 1]) {
            const stache = new THREE.Mesh(new THREE.SphereGeometry(0.135, 10, 8), whiteFurMat);
            stache.position.set(0.14 * s, -0.12, 0.45);
            stache.scale.set(1.25, 0.65, 0.65);
            stache.rotation.z = -0.22 * s;
            headGroup.add(stache);
        }

        // Bộ râu trắng xù nhiều lớp lượn sóng
        const beardOffsets = [
            [0, -0.3, 0.34, 0.24],
            [-0.2, -0.26, 0.31, 0.2],
            [0.2, -0.26, 0.31, 0.2],
            [-0.32, -0.18, 0.26, 0.16],
            [0.32, -0.18, 0.26, 0.16],
            [0, -0.44, 0.28, 0.17]
        ];
        beardOffsets.forEach(([bx, by, bz, br]) => {
            const puff = new THREE.Mesh(new THREE.DodecahedronGeometry(br, 1), whiteFurMat);
            puff.position.set(bx, by, bz);
            headGroup.add(puff);
        });

        // Mũ đỏ Giáng Sinh có viền lông trắng dày và quả bông tròn rủ sang bên
        const hatGroup = new THREE.Group();
        hatGroup.position.set(0, 0.28, -0.02);
        hatGroup.rotation.x = -0.12;
        headGroup.add(hatGroup);

        const hatBrim = new THREE.Mesh(new THREE.TorusGeometry(0.42, 0.125, 10, 18), whiteFurMat);
        hatBrim.rotation.x = Math.PI / 2;
        hatGroup.add(hatBrim);

        const hatCone = new THREE.Mesh(new THREE.ConeGeometry(0.42, 0.62, 10), redSuitMat);
        hatCone.position.set(0, 0.3, 0);
        hatGroup.add(hatCone);

        // Đuôi mũ rủ sang phải
        const hatTip = new THREE.Mesh(new THREE.ConeGeometry(0.18, 0.42, 8), redSuitMat);
        hatTip.position.set(0.28, 0.32, -0.06);
        hatTip.rotation.z = -1.95;
        hatGroup.add(hatTip);

        const pomPom = new THREE.Mesh(new THREE.DodecahedronGeometry(0.145, 1), whiteFurMat);
        pomPom.position.set(0.5, 0.22, -0.06);
        hatGroup.add(pomPom);

        // Vệt bụi giấy vàng lấp lánh
        const trailCount = 55;
        const trailPos = new Float32Array(trailCount * 3);
        const trailLife = new Float32Array(trailCount);
        for (let i = 0; i < trailCount; i++) trailPos[i * 3 + 1] = -99;
        const trailGeo = new THREE.BufferGeometry();
        trailGeo.setAttribute('position', new THREE.BufferAttribute(trailPos, 3));
        const trailPts = new THREE.Points(trailGeo, new THREE.PointsMaterial({
            color: 0xffdf7a, size: 0.42, map: ledTex, transparent: true, blending: THREE.AdditiveBlending, depthWrite: false
        }));
        diorama.add(trailPts);
        let trailIdx = 0;

        /* 8. THỜI TIẾT MƯA TUYẾT RƠI (Tuyết giấy + Mưa giọt giấy liên tục) */
        const snowCount = 680;
        const snowPos = new Float32Array(snowCount * 3);
        for (let i = 0; i < snowCount; i++) {
            snowPos[i * 3] = (Math.random() - 0.5) * 28;
            snowPos[i * 3 + 1] = Math.random() * 19;
            snowPos[i * 3 + 2] = (Math.random() - 0.5) * 24;
        }
        const snowGeo = new THREE.BufferGeometry();
        snowGeo.setAttribute('position', new THREE.BufferAttribute(snowPos, 3));
        const snowMat = new THREE.PointsMaterial({ color: 0xfffdf8, size: 0.31, transparent: true, opacity: 0.92, depthWrite: false });
        const snowSys = new THREE.Points(snowGeo, snowMat);
        diorama.add(snowSys);

        const rainCount = 220;
        const rainPos = new Float32Array(rainCount * 6);
        for (let i = 0; i < rainCount; i++) {
            const x = (Math.random() - 0.5) * 22, y = Math.random() * 17, z = (Math.random() - 0.5) * 18;
            rainPos[i * 6] = x; rainPos[i * 6 + 1] = y; rainPos[i * 6 + 2] = z;
            rainPos[i * 6 + 3] = x + 0.14; rainPos[i * 6 + 4] = y - 0.9; rainPos[i * 6 + 5] = z;
        }
        const rainGeo = new THREE.BufferGeometry();
        rainGeo.setAttribute('position', new THREE.BufferAttribute(rainPos, 3));
        const rainMat = new THREE.LineBasicMaterial({ color: 0x9ec5fe, transparent: true, opacity: 0.42 });
        const rainSys = new THREE.LineSegments(rainGeo, rainMat);
        diorama.add(rainSys);

        /* 9. Đom đóm ấm áp quanh cây */
        const ffCount = 48;
        const ffPos = new Float32Array(ffCount * 3);
        const ffMeta = [];
        for (let i = 0; i < ffCount; i++) {
            const a = Math.random() * Math.PI * 2, r = 3.2 + Math.random() * 4.5, y = 1.2 + Math.random() * 7.8;
            ffPos[i * 3] = Math.cos(a) * r; ffPos[i * 3 + 1] = y; ffPos[i * 3 + 2] = Math.sin(a) * r;
            ffMeta.push({ a, r, y, sp: 0.2 + Math.random() * 0.28, ph: Math.random() * Math.PI * 2 });
        }
        const ffGeo = new THREE.BufferGeometry();
        ffGeo.setAttribute('position', new THREE.BufferAttribute(ffPos, 3));
        const ffPts = new THREE.Points(ffGeo, new THREE.PointsMaterial({
            color: 0xffe484, size: 0.36, map: ledTex, transparent: true, blending: THREE.AdditiveBlending, depthWrite: false
        }));
        diorama.add(ffPts);

        /* =====================================================================
           9B. CẬU BÉ XÂY NGƯỜI TUYẾT (CHIBI PAPERCRAFT - PHÍA TRƯỚC BÊN TRÁI)
           ===================================================================== */
        const snowmanScene = new THREE.Group();
        snowmanScene.position.set(-4.8, 0.28, 3.4);
        snowmanScene.rotation.y = 0.55;
        diorama.add(snowmanScene);

        // Người tuyết 3 tầng giấy trắng kem
        const snowmanGroup = new THREE.Group();
        snowmanGroup.position.set(0.65, 0, 0.15);
        snowmanScene.add(snowmanGroup);

        const snowPaperMat = paperMat(0xfffaf2, { roughness: 0.94 });
        const twigMat = paperMat(0x6e472b, { roughness: 0.92 });
        const carrotMat = paperMat(0xf07c2e, { roughness: 0.85 });
        const hatDarkMat = paperMat(0x2b242c, { roughness: 0.86 });
        const tealJacketMat = paperMat(0x2f7d99, { roughness: 0.88 });
        const creamMat = paperMat(0xf7ead4, { roughness: 0.9 });

        const smBottom = new THREE.Mesh(new THREE.DodecahedronGeometry(0.62, 1), snowPaperMat);
        smBottom.position.y = 0.52;
        smBottom.castShadow = true;
        smBottom.receiveShadow = true;
        snowmanGroup.add(smBottom);

        const smMid = new THREE.Mesh(new THREE.DodecahedronGeometry(0.45, 1), snowPaperMat);
        smMid.position.y = 1.24;
        smMid.castShadow = true;
        snowmanGroup.add(smMid);

        const smHead = new THREE.Mesh(new THREE.DodecahedronGeometry(0.32, 1), snowPaperMat);
        smHead.position.y = 1.82;
        smHead.castShadow = true;
        snowmanGroup.add(smHead);

        // Mũi cà rốt
        const carrotNose = new THREE.Mesh(new THREE.ConeGeometry(0.06, 0.3, 6), carrotMat);
        carrotNose.rotation.x = Math.PI / 2;
        carrotNose.position.set(0, 1.82, 0.38);
        snowmanGroup.add(carrotNose);

        // Mắt tròn đen long lanh
        for (const s of [-1, 1]) {
            const smEye = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), eyeBlackMat);
            smEye.position.set(0.1 * s, 1.9, 0.28);
            snowmanGroup.add(smEye);
        }

        // Khăn quàng đỏ & nút áo nhiều màu
        const smScarf = new THREE.Mesh(new THREE.TorusGeometry(0.31, 0.07, 8, 16), redSuitMat);
        smScarf.rotation.x = Math.PI / 2;
        smScarf.position.y = 1.56;
        snowmanGroup.add(smScarf);

        const smScarfTail = new THREE.Mesh(new THREE.BoxGeometry(0.12, 0.36, 0.05), redSuitMat);
        smScarfTail.position.set(0.2, 1.4, 0.28);
        smScarfTail.rotation.z = -0.22;
        snowmanGroup.add(smScarfTail);

        const smBtnColors = [0xd9534f, 0x2f7d99, 0xf0c259];
        smBtnColors.forEach((col, i) => {
            const btn = new THREE.Mesh(new THREE.SphereGeometry(0.045, 8, 8), paperMat(col));
            btn.position.set(0, 1.42 - i * 0.17, 0.43 - Math.abs(i - 1) * 0.03);
            snowmanGroup.add(btn);
        });

        // Cánh tay cành cây
        for (const s of [-1, 1]) {
            const twig = new THREE.Mesh(new THREE.CylinderGeometry(0.025, 0.035, 0.62, 5), twigMat);
            twig.position.set(0.58 * s, 1.32, 0);
            twig.rotation.z = -1.15 * s;
            snowmanGroup.add(twig);
        }

        // Mũ chóp nhỏ xinh cho người tuyết
        const topHatBrim = new THREE.Mesh(new THREE.CylinderGeometry(0.34, 0.34, 0.05, 12), hatDarkMat);
        topHatBrim.position.y = 2.08;
        snowmanGroup.add(topHatBrim);

        const topHatCrown = new THREE.Mesh(new THREE.CylinderGeometry(0.22, 0.24, 0.32, 12), hatDarkMat);
        topHatCrown.position.y = 2.26;
        snowmanGroup.add(topHatCrown);

        const topHatBand = new THREE.Mesh(new THREE.CylinderGeometry(0.232, 0.235, 0.07, 12), redSuitMat);
        topHatBand.position.y = 2.16;
        snowmanGroup.add(topHatBand);

        // Cậu bé Chibi xây người tuyết
        const boyGroup = new THREE.Group();
        boyGroup.position.set(-0.68, 0, 0.22);
        boyGroup.rotation.y = 1.05; // Quay mặt về phía người tuyết
        snowmanScene.add(boyGroup);

        const boyBody = new THREE.Mesh(new THREE.CylinderGeometry(0.24, 0.3, 0.56, 10), tealJacketMat);
        boyBody.position.y = 0.48;
        boyBody.castShadow = true;
        boyGroup.add(boyBody);

        const boyScarf = new THREE.Mesh(new THREE.TorusGeometry(0.23, 0.06, 8, 14), redSuitMat);
        boyScarf.rotation.x = Math.PI / 2;
        boyScarf.position.y = 0.74;
        boyGroup.add(boyScarf);

        // Ủng nâu nhỏ
        for (const s of [-1, 1]) {
            const bBoot = new THREE.Mesh(new THREE.BoxGeometry(0.14, 0.18, 0.22), twigMat);
            bBoot.position.set(0.12 * s, 0.1, 0.04);
            boyGroup.add(bBoot);
        }

        // Đầu Chibi cậu bé
        const boyHeadGroup = new THREE.Group();
        boyHeadGroup.position.y = 1.1;
        boyGroup.add(boyHeadGroup);

        const boyHead = new THREE.Mesh(new THREE.DodecahedronGeometry(0.36, 1), skinMat);
        boyHead.castShadow = true;
        boyHeadGroup.add(boyHead);

        for (const s of [-1, 1]) {
            const bEye = new THREE.Mesh(new THREE.SphereGeometry(0.062, 8, 8), eyeBlackMat);
            bEye.position.set(0.13 * s, 0.02, 0.32);
            bEye.scale.set(0.9, 1.1, 0.55);
            boyHeadGroup.add(bEye);

            const bGlint = new THREE.Mesh(new THREE.SphereGeometry(0.022, 6, 6), eyeGlintMat);
            bGlint.position.set(0.12 * s + 0.015, 0.05, 0.355);
            boyHeadGroup.add(bGlint);

            const bCheek = new THREE.Mesh(new THREE.CylinderGeometry(0.065, 0.065, 0.02, 8), blushMat);
            bCheek.rotation.x = Math.PI / 2;
            bCheek.position.set(0.2 * s, -0.07, 0.3);
            boyHeadGroup.add(bCheek);
        }

        // Mũ len đỏ viền kem có quả bông
        const boyBeanie = new THREE.Mesh(new THREE.SphereGeometry(0.37, 12, 10, 0, Math.PI * 2, 0, Math.PI * 0.58), redSuitMat);
        boyBeanie.position.y = 0.08;
        boyHeadGroup.add(boyBeanie);

        const boyBeanieRim = new THREE.Mesh(new THREE.TorusGeometry(0.35, 0.07, 8, 16), creamMat);
        boyBeanieRim.rotation.x = Math.PI / 2;
        boyBeanieRim.position.y = 0.14;
        boyHeadGroup.add(boyBeanieRim);

        const boyPom = new THREE.Mesh(new THREE.DodecahedronGeometry(0.1, 1), creamMat);
        boyPom.position.set(0, 0.48, -0.04);
        boyHeadGroup.add(boyPom);

        // Tay cậu bé cử động đắp tuyết
        const boyArms = [];
        for (const s of [-1, 1]) {
            const pivot = new THREE.Group();
            pivot.position.set(0.28 * s, 0.68, 0.06);
            pivot.rotation.x = -0.85;
            pivot.rotation.z = -0.15 * s;

            const sleeve = new THREE.Mesh(new THREE.CylinderGeometry(0.08, 0.09, 0.34, 8), tealJacketMat);
            sleeve.position.y = -0.16;
            pivot.add(sleeve);

            const glove = new THREE.Mesh(new THREE.SphereGeometry(0.09, 8, 8), redSuitMat);
            glove.position.y = -0.34;
            pivot.add(glove);

            boyGroup.add(pivot);
            boyArms.push(pivot);
        }

        /* =====================================================================
           9C. 2 YÊU TINH CHIBI ĐANG GÓI QUÀ (PHÍA TRƯỚC BÊN PHẢI)
           ===================================================================== */
        const elvesScene = new THREE.Group();
        elvesScene.position.set(4.9, 0.28, 3.2);
        elvesScene.rotation.y = -0.58;
        diorama.add(elvesScene);

        // Bàn gói quà gỗ kraft ở giữa
        const kraftMat = paperMat(0xb08456, { roughness: 0.92 });
        const tableTop = new THREE.Mesh(new THREE.BoxGeometry(1.75, 0.12, 0.95), kraftMat);
        tableTop.position.y = 0.68;
        tableTop.castShadow = true;
        tableTop.receiveShadow = true;
        elvesScene.add(tableTop);

        for (const lx of [-0.72, 0.72]) {
            for (const lz of [-0.34, 0.34]) {
                const leg = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.68, 0.1), twigMat);
                leg.position.set(lx, 0.34, lz);
                leg.castShadow = true;
                elvesScene.add(leg);
            }
        }

        // Hộp quà đang gói & cuộn ruy băng trên bàn
        const tblGift1 = new THREE.Mesh(new THREE.BoxGeometry(0.54, 0.42, 0.5), paperMat(0xc94c4c));
        tblGift1.position.set(-0.22, 0.95, 0.04);
        tblGift1.rotation.y = 0.22;
        tblGift1.castShadow = true;
        elvesScene.add(tblGift1);

        const tblRib1 = new THREE.Mesh(new THREE.BoxGeometry(0.56, 0.44, 0.1), goldTrimMat);
        tblRib1.position.copy(tblGift1.position);
        tblRib1.rotation.copy(tblGift1.rotation);
        elvesScene.add(tblRib1);

        const tblGift2 = new THREE.Mesh(new THREE.BoxGeometry(0.4, 0.32, 0.4), paperMat(0x5a8f69));
        tblGift2.position.set(0.38, 0.9, -0.06);
        tblGift2.rotation.y = -0.3;
        tblGift2.castShadow = true;
        elvesScene.add(tblGift2);

        const spool = new THREE.Mesh(new THREE.CylinderGeometry(0.1, 0.1, 0.18, 10), goldTrimMat);
        spool.position.set(0.12, 0.83, 0.28);
        spool.rotation.z = Math.PI / 2;
        elvesScene.add(spool);

        // Hàm tạo yêu tinh Giáng Sinh Chibi
        function createChibiElf(tunicCol, hatCol) {
            const elf = new THREE.Group();
            const tunicMat = paperMat(tunicCol, { roughness: 0.88 });
            const hatMat = paperMat(hatCol, { roughness: 0.88 });

            const body = new THREE.Mesh(new THREE.CylinderGeometry(0.2, 0.28, 0.52, 10), tunicMat);
            body.position.y = 0.44;
            body.castShadow = true;
            elf.add(body);

            const belt = new THREE.Mesh(new THREE.CylinderGeometry(0.235, 0.245, 0.09, 10), beltBlackMat);
            belt.position.y = 0.38;
            elf.add(belt);

            const buckle = new THREE.Mesh(new THREE.BoxGeometry(0.11, 0.11, 0.05), goldTrimMat);
            buckle.position.set(0, 0.38, 0.24);
            elf.add(buckle);

            for (const s of [-1, 1]) {
                const shoe = new THREE.Mesh(new THREE.BoxGeometry(0.13, 0.14, 0.22), beltBlackMat);
                shoe.position.set(0.1 * s, 0.08, 0.04);
                elf.add(shoe);
            }

            const headGroup = new THREE.Group();
            headGroup.position.y = 1.02;
            elf.add(headGroup);

            const head = new THREE.Mesh(new THREE.DodecahedronGeometry(0.32, 1), skinMat);
            head.castShadow = true;
            headGroup.add(head);

            // Tai nhọn đặc trưng yêu tinh
            for (const s of [-1, 1]) {
                const ear = new THREE.Mesh(new THREE.ConeGeometry(0.08, 0.22, 5), skinMat);
                ear.position.set(0.34 * s, 0.02, -0.02);
                ear.rotation.z = -1.35 * s;
                headGroup.add(ear);

                const eEye = new THREE.Mesh(new THREE.SphereGeometry(0.058, 8, 8), eyeBlackMat);
                eEye.position.set(0.115 * s, 0.02, 0.285);
                eEye.scale.set(0.92, 1.1, 0.55);
                headGroup.add(eEye);

                const eGlint = new THREE.Mesh(new THREE.SphereGeometry(0.02, 6, 6), eyeGlintMat);
                eGlint.position.set(0.105 * s + 0.015, 0.05, 0.318);
                headGroup.add(eGlint);

                const eCheek = new THREE.Mesh(new THREE.CylinderGeometry(0.055, 0.055, 0.02, 8), blushMat);
                eCheek.rotation.x = Math.PI / 2;
                eCheek.position.set(0.18 * s, -0.06, 0.27);
                headGroup.add(eCheek);
            }

            // Mũ chóp yêu tinh có viền trắng & chuông vàng
            const hatBrim = new THREE.Mesh(new THREE.TorusGeometry(0.31, 0.075, 8, 14), whiteFurMat);
            hatBrim.rotation.x = Math.PI / 2;
            hatBrim.position.y = 0.2;
            headGroup.add(hatBrim);

            const hatCone = new THREE.Mesh(new THREE.ConeGeometry(0.31, 0.54, 10), hatMat);
            hatCone.position.set(0, 0.44, -0.02);
            hatCone.rotation.x = -0.15;
            headGroup.add(hatCone);

            const bell = new THREE.Mesh(new THREE.SphereGeometry(0.065, 8, 8), goldTrimMat);
            bell.position.set(0, 0.7, -0.08);
            headGroup.add(bell);

            // Hai tay cử động gói quà
            const arms = [];
            for (const s of [-1, 1]) {
                const pivot = new THREE.Group();
                pivot.position.set(0.25 * s, 0.62, 0.08);
                pivot.rotation.x = -0.95;

                const sleeve = new THREE.Mesh(new THREE.CylinderGeometry(0.072, 0.082, 0.32, 8), tunicMat);
                sleeve.position.y = -0.15;
                pivot.add(sleeve);

                const hand = new THREE.Mesh(new THREE.SphereGeometry(0.08, 8, 8), skinMat);
                hand.position.y = -0.32;
                pivot.add(hand);

                elf.add(pivot);
                arms.push(pivot);
            }
            elf.userData.arms = arms;
            return elf;
        }

        const elf1 = createChibiElf(0x2b6e52, 0xc93b3b); // Áo xanh, mũ đỏ
        elf1.position.set(-0.56, 0, -0.68);
        elf1.rotation.y = 0.25;
        elvesScene.add(elf1);

        const elf2 = createChibiElf(0xc93b3b, 0x2b6e52); // Áo đỏ, mũ xanh
        elf2.position.set(0.56, 0, -0.64);
        elf2.rotation.y = -0.28;
        elvesScene.add(elf2);
        const elvesList = [elf1, elf2];

        /* 10. Hiệu ứng pháo hoa lấp lánh khi bấm / chạm vào màn hình (tự mờ sau 1.5s) */
        const sparkCount = 240;
        const sparkPos = new Float32Array(sparkCount * 3);
        const sparkCol = new Float32Array(sparkCount * 3);
        const sparkBaseCol = [];
        const sparkVel = [];
        const sparkLife = new Float32Array(sparkCount);
        const sparkMaxLife = 1.5;
        const fwPalette = [
            new THREE.Color(0xffe066), // Vàng kim
            new THREE.Color(0xffffff), // Trắng sáng
            new THREE.Color(0xff9f9f), // Hồng đỏ
            new THREE.Color(0x7ae582), // Xanh lá nhẹ
            new THREE.Color(0x90e0ef), // Xanh băng
            new THREE.Color(0xffb703)  // Cam ấm
        ];
        for (let i = 0; i < sparkCount; i++) {
            sparkPos[i * 3 + 1] = -999;
            sparkCol[i * 3] = 0;
            sparkCol[i * 3 + 1] = 0;
            sparkCol[i * 3 + 2] = 0;
            sparkBaseCol.push(new THREE.Color(0xffe066));
            sparkVel.push(new THREE.Vector3());
            sparkLife[i] = 0;
        }
        const sparkGeo = new THREE.BufferGeometry();
        sparkGeo.setAttribute('position', new THREE.BufferAttribute(sparkPos, 3));
        sparkGeo.setAttribute('color', new THREE.BufferAttribute(sparkCol, 3));
        const sparkPts = new THREE.Points(sparkGeo, new THREE.PointsMaterial({
            size: 1.35,
            map: ledTex,
            vertexColors: true,
            transparent: true,
            opacity: 1.0,
            blending: THREE.AdditiveBlending,
            depthWrite: false,
            depthTest: false
        }));
        sparkPts.renderOrder = 999;
        scene.add(sparkPts);
        let sparkIdx = 0;

        const pointerNDC = new THREE.Vector2();
        const sparkRaycaster = new THREE.Raycaster();
        const sparkPlane = new THREE.Plane(new THREE.Vector3(0, 0, 1), -11.5);
        const sparkHit = new THREE.Vector3();

        function spawnClickSparks(clientX, clientY) {
            pointerNDC.x = (clientX / window.innerWidth) * 2 - 1;
            pointerNDC.y = -(clientY / window.innerHeight) * 2 + 1;
            sparkRaycaster.setFromCamera(pointerNDC, camera);
            if (!sparkRaycaster.ray.intersectPlane(sparkPlane, sparkHit)) return;

            const burstCount = 34;
            const ringColor = fwPalette[Math.floor(Math.random() * fwPalette.length)];
            for (let k = 0; k < burstCount; k++) {
                const i = sparkIdx;
                sparkPos[i * 3] = sparkHit.x;
                sparkPos[i * 3 + 1] = sparkHit.y;
                sparkPos[i * 3 + 2] = sparkHit.z;

                // Tỏa tròn 360° đều như pháo hoa
                const ang = (k / burstCount) * Math.PI * 2 + (Math.random() - 0.5) * 0.2;
                const spd = 2.6 + Math.random() * 4.2;
                sparkVel[i].set(
                    Math.cos(ang) * spd,
                    Math.sin(ang) * spd,
                    (Math.random() - 0.5) * 2.0
                );

                // Kết hợp màu chủ đạo và màu ngẫu nhiên để pháo hoa rực rỡ
                const col = k % 3 === 0 ? fwPalette[Math.floor(Math.random() * fwPalette.length)] : ringColor;
                sparkBaseCol[i].copy(col);
                sparkCol[i * 3] = col.r;
                sparkCol[i * 3 + 1] = col.g;
                sparkCol[i * 3 + 2] = col.b;

                sparkLife[i] = sparkMaxLife;
                sparkIdx = (sparkIdx + 1) % sparkCount;
            }
            sparkGeo.attributes.position.needsUpdate = true;
            sparkGeo.attributes.color.needsUpdate = true;
        }

        /* =====================================================================
           5. KHÓA GÓC NHÌN CHÍNH DIỆN, CHẠM BẬT NHẠC NỀN & MỞ THƯ
           ===================================================================== */
        const fixedPitch = 0.22;

        // Chạm vào màn hình sẽ bật nhạc nền ở lần đầu tiên & tạo hạt sáng nhỏ lấp lánh
        container.addEventListener('pointerdown', (e) => {
            spawnClickSparks(e.clientX, e.clientY);
            if (!hasInteracted) {
                hasInteracted = true;
                startMusic();
            }
        });

        const curtainEl = document.getElementById('opening-curtain');
        const curtainLabelEl = document.getElementById('curtain-label');
        const audioHint = document.getElementById('audio-hint');
        const btnReplay = document.getElementById('btn-replay');
        const btnAudio = document.getElementById('btn-audio');
        const audioIcon = document.getElementById('audio-icon');
        const audioText = document.getElementById('audio-text');

        // Phần tử cho tính năng mở thư
        const btnLetter = document.getElementById('btn-letter');
        const letterModal = document.getElementById('letter-modal');
        const envelopeWrapper = document.getElementById('envelope-wrapper');
        const waxSeal = document.getElementById('wax-seal');
        const btnCloseLetter = document.getElementById('btn-close-letter');

        function openLetterModal() {
            letterModal.classList.add('visible');
            letterModal.setAttribute('aria-hidden', 'false');
        }

        function closeLetterModal() {
            envelopeWrapper.classList.remove('opened');
            setTimeout(() => {
                letterModal.classList.remove('visible');
                letterModal.setAttribute('aria-hidden', 'true');
            }, 380);
        }

        btnLetter.addEventListener('click', openLetterModal);

        envelopeWrapper.addEventListener('click', (e) => {
            if (e.target.closest('#btn-close-letter')) return;
            if (!envelopeWrapper.classList.contains('opened')) {
                envelopeWrapper.classList.add('opened');
            }
        });

        waxSeal.addEventListener('click', (e) => {
            e.stopPropagation();
            envelopeWrapper.classList.add('opened');
        });

        btnCloseLetter.addEventListener('click', (e) => {
            e.stopPropagation();
            closeLetterModal();
        });

        // Nhấn ra ngoài phong bì để đóng
        letterModal.addEventListener('click', (e) => {
            if (e.target === letterModal) {
                closeLetterModal();
            }
        });

        function openCurtain() {
            resetStoryState();
            curtainEl.classList.remove('opened');
            curtainLabelEl.classList.remove('opened');
            void curtainEl.offsetWidth;
            setTimeout(() => {
                curtainEl.classList.add('opened');
                curtainLabelEl.classList.add('opened');
            }, 120);
        }

        function updateAudioUI() {
            if (!musicAudio.paused) {
                audioIcon.textContent = '🔊';
                audioText.textContent = 'Tắt nhạc';
                btnAudio.classList.add('active');
                audioHint.classList.add('hidden');
            } else {
                audioIcon.textContent = '🔇';
                audioText.textContent = 'Bật nhạc';
                btnAudio.classList.remove('active');
            }
        }

        let elapsed = 0, lastNow = performance.now();

        btnReplay.addEventListener('click', () => {
            elapsed = 0;
            openCurtain();
        });
        btnAudio.addEventListener('click', () => {
            hasInteracted = true;
            toggleMusic();
        });

        // Phát nhạc ngay trong lần chạm đầu tiên trên sân khấu (trình duyệt yêu cầu thao tác người dùng).
        container.addEventListener('pointerdown', (event) => {
            if (!hasInteracted) {
                hasInteracted = true;
                startMusic();
            }
        }, { once: true });

        /* =====================================================================
           6. VÒNG LẶP ANIMATION
           ===================================================================== */
        function animate(now) {
            requestAnimationFrame(animate);
            const rawDt = Math.min((now - lastNow) / 1000, 0.05);
            lastNow = now;
            elapsed += rawDt;
            const t = elapsed, dt = rawDt;

            // Khóa cố định góc nhìn chính diện hơi chếch nhẹ lên cao để thấy trọn sân khấu
            const dist = window.innerWidth < 640 ? 29.0 : 23.2;
            camera.position.set(
                0,
                Math.sin(fixedPitch) * dist + 2.6,
                Math.cos(fixedPitch) * dist
            );
            camera.lookAt(0, 4.4, 0);

            topStar.rotation.y = t * 0.8;
            banner.position.y = 10.6 + Math.sin(t * 1.2) * 0.16;
            hangingStars.forEach(hs => {
                hs.mesh.position.y = hs.baseY + Math.sin(t * 1.3 + hs.phase) * 0.12;
                hs.mesh.rotation.y = Math.sin(t * 0.7 + hs.phase) * 0.25;
            });

            // GIAI ĐOẠN 1: Cây thông từ từ chồi lên sau khi màn rèm mở (~2.2s - ~5.85s)
            const trunkP = springProgress(t, 2.2, 0.75);
            if (trunkP > 0.001) {
                trunk.visible = true;
                const hScale = Math.max(0.001, trunkP);
                const xzScale = Math.max(0.01, Math.min(1.08, trunkP * 1.15));
                trunk.scale.set(xzScale, hScale, xzScale);
                trunk.position.y = 0.12 + 1.13 * hScale;
            } else {
                trunk.visible = false;
            }

            treeTiers.forEach(tier => {
                const p = springProgress(t, tier.appearAt, 0.68);
                if (p > 0.001) {
                    tier.pivot.visible = true;
                    const s = Math.max(0.001, p);
                    tier.pivot.scale.set(s, Math.max(0.001, p * 1.04), s);
                    tier.pivot.rotation.y = tier.baseRotY + (1 - Math.min(1, p)) * 0.35;
                } else {
                    tier.pivot.visible = false;
                }
            });

            treeOrnaments.forEach(orn => {
                const p = springProgress(t, orn.appearAt, 0.5);
                if (p > 0.001) {
                    orn.obj.visible = true;
                    orn.obj.scale.setScalar(Math.max(0.001, p * orn.targetScale));
                } else {
                    orn.obj.visible = false;
                }
            });

            const starP = springProgress(t, 5.25, 0.65);
            if (starP > 0.001) {
                topStar.visible = true;
                topStar.scale.setScalar(Math.max(0.001, starP));
                topStar.position.y = 10.6 + (1 - Math.min(1, starP)) * 0.65;
            } else {
                topStar.visible = false;
            }

            ledSprites.forEach(l => {
                const appearP = springProgress(t, l.appearAt, 0.45);
                if (appearP > 0.001) {
                    l.sp.visible = true;
                    const b = 0.55 + Math.sin(t * l.speed + l.phase) * 0.45;
                    const sz = (0.65 + b * 0.45) * appearP;
                    l.sp.scale.set(Math.max(0.001, sz), Math.max(0.001, sz), 1);
                } else {
                    l.sp.visible = false;
                }
            });

            // GIAI ĐOẠN 2: Những món quà rớt xuống quanh gốc cây (~5.65s - ~7.7s)
            gifts.forEach((g, i) => {
                const u = g.userData;
                if (t < u.dropStartAt) {
                    g.visible = false;
                    return;
                }
                g.visible = true;
                const fallDur = 0.95;
                const localT = t - u.dropStartAt;
                if (localT < fallDur) {
                    const f = localT / fallDur;
                    const accelY = f * f;
                    g.position.y = u.dropStartY + (u.homeY - u.dropStartY) * accelY;
                    const tilt = (1 - f) * 0.22;
                    g.rotation.set(tilt, u.baseRotY + f * 0.35, -tilt);
                    u.bowGroup.rotation.z = Math.sin(f * Math.PI * 3) * 0.14;
                } else {
                    const settleT = localT - fallDur;
                    const bounce = Math.abs(Math.sin(settleT * Math.PI * 2.2)) * Math.exp(-settleT * 3.8) * 0.24;
                    g.position.y = u.homeY + bounce;
                    g.rotation.x = Math.sin(settleT * 10) * Math.exp(-settleT * 4.5) * 0.05;
                    g.rotation.z = Math.cos(settleT * 10) * Math.exp(-settleT * 4.5) * 0.05;
                    g.rotation.y += dt * (0.24 + (i % 3) * 0.08);
                    u.bowGroup.rotation.z = Math.sin(settleT * 9) * Math.exp(-settleT * 3.5) * 0.16;
                }
            });

            // GIAI ĐOẠN 3: Ông già Noel Chibi & đàn tuần lộc bay 360° xung quanh cây thông (không chạm background ở z = -12.8)
            const santaStartAt = 7.6;
            if (t < santaStartAt) {
                sleighRig.visible = false;
            } else {
                sleighRig.visible = true;
                const santaElapsed = t - santaStartAt;
                const cy = santaElapsed % 24;
                let sx, sy, sz, nx, ny, nz;
                if (cy < 10) {
                    // Đáp xuống theo quỹ đạo xoắn ốc quanh cây thông
                    const p = cy / 10;
                    const a = p * Math.PI * 3.0;
                    const r = 7.8 - p * 1.4;
                    const h = 9.4 * (1 - p) + 0.55;
                    sx = Math.cos(a) * r; sz = Math.sin(a) * r; sy = h;
                    const p2 = p + 0.02;
                    const a2 = p2 * Math.PI * 3.0;
                    const r2 = 7.8 - p2 * 1.4;
                    nx = Math.cos(a2) * r2; nz = Math.sin(a2) * r2; ny = 9.4 * (1 - p2) + 0.55;
                } else {
                    // Lượn vòng tròn 360° quanh cây thông và các hộp quà
                    const a = 3.0 * Math.PI + (cy - 10) * 0.52;
                    const r = 6.4;
                    sx = Math.cos(a) * r; sz = Math.sin(a) * r; sy = 0.55 + Math.sin(t * 1.8) * 0.15;
                    nx = Math.cos(a + 0.08) * r; nz = Math.sin(a + 0.08) * r; ny = 0.55 + Math.sin((t + 0.08) * 1.8) * 0.15;
                }

                const entryScale = Math.min(1, 0.15 + santaElapsed * 1.4);
                sleighRig.scale.setScalar(entryScale);
                sleighRig.position.set(sx, sy, sz);
                sleighRig.lookAt(nx, ny, nz);

                // Tuần lộc chibi phi nước đại đáng yêu
                reindeers.forEach((d, idx) => {
                    d.userData.legs.forEach((leg, li) => {
                        leg.rotation.x = Math.sin(t * 9 + idx + (li % 2 ? Math.PI : 0)) * 0.45;
                    });
                });

                // Ông già Noel chibi vẫy tay chào vui vẻ
                santaArms[0].rotation.z = 0.72 + Math.sin(t * 4.5) * 0.22;
                santaArms[1].rotation.z = -0.95 - Math.sin(t * 5.2) * 0.26;

                trailPos[trailIdx * 3] = sx + (Math.random() - 0.5) * 0.45;
                trailPos[trailIdx * 3 + 1] = sy + 0.35;
                trailPos[trailIdx * 3 + 2] = sz + (Math.random() - 0.5) * 0.45;
                trailLife[trailIdx] = 1;
                trailIdx = (trailIdx + 1) % trailCount;
            }

            for (let i = 0; i < trailCount; i++) {
                if (trailLife[i] > 0) {
                    trailLife[i] -= dt * 0.9;
                    trailPos[i * 3 + 1] -= dt * 0.35;
                } else trailPos[i * 3 + 1] = -99;
            }
            trailGeo.attributes.position.needsUpdate = true;

            // Hiệu ứng mưa tuyết rơi liên tục
            const sa = snowGeo.attributes.position.array;
            for (let i = 0; i < snowCount; i++) {
                sa[i * 3 + 1] -= 1.95 * dt;
                sa[i * 3] += Math.sin(t + i) * 0.3 * dt;
                if (sa[i * 3 + 1] < 0.2) sa[i * 3 + 1] = 18.5;
            }
            snowGeo.attributes.position.needsUpdate = true;

            const ra = rainGeo.attributes.position.array;
            for (let i = 0; i < rainCount; i++) {
                const idx = i * 6;
                ra[idx] -= 1.8 * dt; ra[idx + 1] -= 14.5 * dt;
                ra[idx + 3] = ra[idx] + 0.14; ra[idx + 4] = ra[idx + 1] - 0.9;
                if (ra[idx + 1] < 0.2) {
                    const nx = (Math.random() - 0.5) * 22;
                    ra[idx] = nx; ra[idx + 1] = 17;
                    ra[idx + 3] = nx + 0.14; ra[idx + 4] = 16.1;
                }
            }
            rainGeo.attributes.position.needsUpdate = true;

            // Đom đóm ấm áp bay quanh cây thông
            const fa = ffGeo.attributes.position.array;
            for (let i = 0; i < ffCount; i++) {
                const m = ffMeta[i];
                m.a += m.sp * dt;
                fa[i * 3] = Math.cos(m.a) * m.r;
                fa[i * 3 + 1] = m.y + Math.sin(t * 1.4 + m.ph) * 0.4;
                fa[i * 3 + 2] = Math.sin(m.a) * m.r;
            }
            ffGeo.attributes.position.needsUpdate = true;

            // Hoạt ảnh cậu bé xây người tuyết & 2 yêu tinh gói quà
            boyArms[0].rotation.x = -0.85 + Math.sin(t * 3.8) * 0.22;
            boyArms[1].rotation.x = -0.85 + Math.cos(t * 3.8) * 0.22;
            boyGroup.position.y = Math.abs(Math.sin(t * 2.2)) * 0.04;

            elvesList.forEach((elf, idx) => {
                const ph = idx * 1.6;
                elf.position.y = Math.abs(Math.sin(t * 2.6 + ph)) * 0.035;
                elf.userData.arms[0].rotation.x = -0.95 + Math.sin(t * 4.6 + ph) * 0.2;
                elf.userData.arms[1].rotation.x = -0.95 + Math.cos(t * 4.6 + ph) * 0.2;
            });

            // Cập nhật pháo hoa lấp lánh (tự mờ dần và biến mất sau 1.5 giây)
            const spArr = sparkGeo.attributes.position.array;
            const scArr = sparkGeo.attributes.color.array;
            let sparkUpdated = false;
            for (let i = 0; i < sparkCount; i++) {
                if (sparkLife[i] > 0) {
                    sparkLife[i] -= dt;
                    // Lực cản không khí giúp pháo hoa bung nhanh rồi chậm dần
                    const drag = Math.exp(-2.4 * dt);
                    sparkVel[i].multiplyScalar(drag);
                    sparkVel[i].y -= 2.8 * dt; // Rủ nhẹ xuống theo trọng lực

                    spArr[i * 3] += sparkVel[i].x * dt;
                    spArr[i * 3 + 1] += sparkVel[i].y * dt;
                    spArr[i * 3 + 2] += sparkVel[i].z * dt;

                    const fade = Math.max(0, sparkLife[i] / sparkMaxLife);
                    const bc = sparkBaseCol[i];
                    scArr[i * 3] = bc.r * fade;
                    scArr[i * 3 + 1] = bc.g * fade;
                    scArr[i * 3 + 2] = bc.b * fade;

                    if (sparkLife[i] <= 0) {
                        spArr[i * 3 + 1] = -999;
                        scArr[i * 3] = scArr[i * 3 + 1] = scArr[i * 3 + 2] = 0;
                    }
                    sparkUpdated = true;
                }
            }
            if (sparkUpdated) {
                sparkGeo.attributes.position.needsUpdate = true;
                sparkGeo.attributes.color.needsUpdate = true;
            }

            renderer.render(scene, camera);
        }

        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });

        window.onload = function () {
            openCurtain();
            lastNow = performance.now();
            requestAnimationFrame(animate);
        };
    </script>
</body>
</html>
