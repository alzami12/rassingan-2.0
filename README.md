<!DOCTYPE html>

<html lang="en">
<head>
  <meta charset="UTF-8" />

<meta
 name="viewport"
 content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no"
/>

  <title>Realistic AR Rasengan</title>

  <style>
    * {
      box-sizing: border-box;
    }

    html,
    body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background: #000;
      font-family: Arial, sans-serif;
      touch-action: none;
    }

    /* Mobile camera */
    #video {
      position: fixed;
      inset: 0;

      width: 100%;
      height: 100%;

      object-fit: cover;

      transform: scaleX(-1);

      background: #000;
    }

    /* Three.js overlay */
    #three-container {
      position: fixed;
      inset: 0;

      width: 100%;
      height: 100%;

      pointer-events: none;
    }

    #three-container canvas {
      display: block;
      width: 100%;
      height: 100%;
    }

    /* Start button */
    #startButton {
      position: fixed;

      left: 50%;
      top: 50%;

      transform: translate(-50%, -50%);

      z-index: 20;

      border: none;
      border-radius: 50px;

      padding: 16px 30px;

      color: white;

      font-size: 17px;
      font-weight: bold;

      background: linear-gradient(
        135deg,
        #0077ff,
        #00d9ff
      );

      box-shadow:
        0 0 15px #00bfff,
        0 0 50px rgba(0, 150, 255, 0.7);

      cursor: pointer;
    }

    #startButton:active {
      transform:
        translate(-50%, -50%)
        scale(0.95);
    }

    /* Status */
    #status {
      position: fixed;

      top: 18px;
      left: 50%;

      transform: translateX(-50%);

      z-index: 20;

      color: white;

      background: rgba(0, 10, 25, 0.65);

      padding: 9px 16px;

      border-radius: 20px;

      font-size: 13px;

      white-space: nowrap;

      backdrop-filter: blur(8px);

      border: 1px solid rgba(
        100,
        220,
        255,
        0.3
      );
    }

    #loading {
      display: none;

      position: fixed;

      left: 50%;
      top: 50%;

      transform: translate(-50%, -50%);

      z-index: 30;

      color: white;

      font-size: 16px;
    }
  </style>

</head>

<body>

  <!-- Camera -->

<video
id="video"
autoplay
playsinline
muted

> </video>

  <!-- Three.js -->

  <div id="three-container"></div>

  <!-- UI -->

  <div id="status">
    Press Start AR
  </div>

  <button id="startButton">
    START RASENGAN AR
  </button>

  <div id="loading">
    Loading...
  </div>

  <!-- MediaPipe -->

  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js"></script>

  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js"></script>

  <!-- Three.js -->

  <script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>

  <script>

    // =========================================================
    // BASIC SETUP
    // =========================================================

    const video =
      document.getElementById("video");

    const container =
      document.getElementById(
        "three-container"
      );

    const status =
      document.getElementById("status");

    const startButton =
      document.getElementById(
        "startButton"
      );

    const loading =
      document.getElementById("loading");


    // =========================================================
    // THREE.JS SCENE
    // =========================================================

    const scene =
      new THREE.Scene();


    /*
      Orthographic camera.

      This makes it easy to place the Rasengan
      directly over the detected hand.
    */

    const camera =
      new THREE.OrthographicCamera(
        -1,
        1,
        1,
        -1,
        0.1,
        100
      );

    camera.position.z = 10;


    // Mobile-friendly renderer
    const renderer =
      new THREE.WebGLRenderer({

        alpha: true,

        antialias: true,

        powerPreference:
          "high-performance"

      });


    renderer.setPixelRatio(

      Math.min(
        window.devicePixelRatio,
        1.5
      )

    );


    renderer.setSize(
      window.innerWidth,
      window.innerHeight
    );


    renderer.setClearColor(
      0x000000,
      0
    );


    container.appendChild(
      renderer.domElement
    );


    // =========================================================
    // MAIN RASENGAN GROUP
    // =========================================================

    const rasengan =
      new THREE.Group();

    rasengan.visible =
      false;

    scene.add(
      rasengan
    );


    // =========================================================
    // DYNAMIC BLUE LIGHT
    // =========================================================

    const blueLight =
      new THREE.PointLight(
        0x00bfff,
        7,
        4
      );

    blueLight.position.z =
      1.5;

    scene.add(
      blueLight
    );


    // =========================================================
    // CORE
    // =========================================================

    /*
      White-blue inner sphere.
      This creates the extremely bright center.
    */

    const coreGeometry =
      new THREE.SphereGeometry(
        0.17,
        32,
        32
      );


    const coreMaterial =
      new THREE.MeshBasicMaterial({

        color:
          0xdfffff

      });


    const core =
      new THREE.Mesh(

        coreGeometry,

        coreMaterial

      );


    rasengan.add(
      core
    );


    // =========================================================
    // CORE GLOW LAYERS
    // =========================================================

    /*
      Several transparent spheres create
      the layered energy glow.
    */

    const glowLayers = [];


    const glowSizes = [

      0.23,

      0.30,

      0.40,

      0.52

    ];


    glowSizes.forEach(

      (size, index) => {

        const geometry =
          new THREE.SphereGeometry(

            size,

            24,

            24

          );


        const material =
          new THREE.MeshBasicMaterial({

            color:
              index % 2 === 0
                ? 0x00bfff
                : 0x0077ff,

            transparent:
              true,

            opacity:
              0.20 /
              (index + 1),

            blending:
              THREE.AdditiveBlending,

            depthWrite:
              false

          });


        const mesh =
          new THREE.Mesh(

            geometry,

            material

          );


        glowLayers.push(
          mesh
        );


        rasengan.add(
          mesh
        );

      }

    );


    // =========================================================
    // ENERGY STREAMS
    // =========================================================

    /*
      Instead of simple TorusGeometry,
      we create irregular curved energy streams.

      Each stream consists of many points
      forming a chaotic spiral.
    */

    const streamCount = 28;

    const streamGroups = [];


    for (
      let s = 0;
      s < streamCount;
      s++
    ) {

      const points = [];

      const radius =
        0.25 +
        Math.random() * 0.12;


      const turns =
        1.5 +
        Math.random() * 2.5;


      const segments = 45;


      const offset =
        Math.random() *
        Math.PI *
        2;


      for (
        let i = 0;
        i < segments;
        i++
      ) {

        const t =
          i /
          (segments - 1);


        const angle =
          offset +
          t *
          Math.PI *
          2 *
          turns;


        /*
          Turbulence.

          These values make the streams
          irregular instead of perfect circles.
        */

        const noise =
          Math.sin(
            t * 17 +
            s
          ) * 0.04;


        const r =
          radius +
          noise;


        const x =
          Math.cos(angle) *
          r;


        const y =
          Math.sin(angle) *
          r;


        const z =
          Math.sin(
            angle * 1.7 +
            s
          ) *
          0.12;


        points.push(

          new THREE.Vector3(
            x,
            y,
            z
          )

        );

      }


      const curve =
        new THREE.CatmullRomCurve3(
          points
        );


      const geometry =
        new THREE.BufferGeometry()
          .setFromPoints(

            curve.getPoints(
              80
            )

          );


      const material =
        new THREE.LineBasicMaterial({

          color:
            s % 3 === 0
              ? 0xffffff
              : s % 2 === 0
                ? 0x00ffff
                : 0x0088ff,

          transparent:
            true,

          opacity:
            0.35 +
            Math.random() * 0.5,

          blending:
            THREE.AdditiveBlending,

          depthWrite:
            false

        });


      const stream =
        new THREE.Line(

          geometry,

          material

        );


      stream.rotation.x =
        Math.random() *
        Math.PI;


      stream.rotation.y =
        Math.random() *
        Math.PI;


      stream.rotation.z =
        Math.random() *
        Math.PI;


      stream.userData.speedX =
        (
          Math.random() -
          0.5
        ) *
        0.04;


      stream.userData.speedY =
        (
          Math.random() -
          0.5
        ) *
        0.07;


      stream.userData.speedZ =
        (
          Math.random() -
          0.5
        ) *
        0.10;


      streamGroups.push(
        stream
      );


      rasengan.add(
        stream
      );

    }


    // =========================================================
    // CHAKRA PARTICLE CLOUD
    // =========================================================

    /*
      Thousands of tiny particles.

      1800 is a good compromise between
      visual quality and mobile performance.
    */

    const particleCount =
      1800;


    const particlePositions =
      new Float32Array(

        particleCount * 3

      );


    const particleData = [];


    for (
      let i = 0;
      i < particleCount;
      i++
    ) {

      const radius =
        0.20 +
        Math.random() *
        0.45;


      const angle =
        Math.random() *
        Math.PI *
        2;


      const height =
        (
          Math.random() -
          0.5
        ) *
        0.7;


      particlePositions[
        i * 3
      ] =
        Math.cos(angle) *
        radius;


      particlePositions[
        i * 3 + 1
      ] =
        height;


      particlePositions[
        i * 3 + 2
      ] =
        Math.sin(angle) *
        radius;


      particleData.push({

        angle:
          angle,

        radius:
          radius,

        speed:
          0.01 +
          Math.random() *
          0.025,

        height:
          height,

        wobble:
          Math.random() *
          Math.PI *
          2

      });

    }


    const particleGeometry =
      new THREE.BufferGeometry();


    particleGeometry.setAttribute(

      "position",

      new THREE.BufferAttribute(

        particlePositions,

        3

      )

    );


    const particleMaterial =
      new THREE.PointsMaterial({

        color:
          0x66ddff,

        size:
          0.018,

        transparent:
          true,

        opacity:
          0.85,

        blending:
          THREE.AdditiveBlending,

        depthWrite:
          false

      });


    const particleCloud =
      new THREE.Points(

        particleGeometry,

        particleMaterial

      );


    rasengan.add(
      particleCloud
    );


    // =========================================================
    // FAST SPIRAL TRAILS
    // =========================================================

    /*
      Large spiral trails create the
      characteristic spinning Rasengan look.
    */

    const spiralTrails = [];


    for (
      let s = 0;
      s < 6;
      s++
    ) {

      const points = [];


      for (
        let i = 0;
        i < 120;
        i++
      ) {

        const t =
          i / 119;


        const angle =
          t *
          Math.PI *
          8;


        const radius =
          0.10 +
          t *
          0.42;


        const x =
          Math.cos(angle) *
          radius;


        const y =
          Math.sin(angle) *
          radius;


        const z =
          (
            t -
            0.5
          ) *
          0.35;


        points.push(

          new THREE.Vector3(
            x,
            y,
            z
          )

        );

      }


      const geometry =
        new THREE.BufferGeometry()
          .setFromPoints(

            points

          );


      const material =
        new THREE.LineBasicMaterial({

          color:
            s % 2 === 0
              ? 0xffffff
              : 0x00ccff,

          transparent:
            true,

          opacity:
            0.7,

          blending:
            THREE.AdditiveBlending,

          depthWrite:
            false

        });


      const spiral =
        new THREE.Line(

          geometry,

          material

        );


      spiral.rotation.x =
        Math.random() *
        Math.PI;


      spiral.rotation.y =
        Math.random() *
        Math.PI;


      spiral.rotation.z =
        Math.random() *
        Math.PI;


      spiral.userData.speed =
        0.02 +
        Math.random() *
        0.04;


      spiralTrails.push(
        spiral
      );


      rasengan.add(
        spiral
      );

    }


    // =========================================================
    // HAND POSITION
    // =========================================================

    let targetX = 0;

    let targetY = 0;

    let currentX = 0;

    let currentY = 0;

    let handDetected =
      false;


    // =========================================================
    // MEDIAPIPE HANDS
    // =========================================================

    const hands =
      new Hands({

        locateFile:
          (file) => {

            return (

              "https://cdn.jsdelivr.net/npm/" +
              "@mediapipe/hands/" +
              file

            );

          }

      });


    hands.setOptions({

      maxNumHands:
        1,

      modelComplexity:
        1,

      minDetectionConfidence:
        0.6,

      minTrackingConfidence:
        0.6

    });


    // =========================================================
    // HAND RESULTS
    // =========================================================

    hands.onResults(

      (results) => {

        if (

          results.multiHandLandmarks &&

          results.multiHandLandmarks
            .length > 0

        ) {

          const landmarks =
            results
              .multiHandLandmarks[0];


          /*
            Palm centre.

            Using multiple landmarks makes
            the Rasengan movement smoother.
          */

          const palmX =

            (

              landmarks[0].x +

              landmarks[5].x +

              landmarks[9].x +

              landmarks[13].x +

              landmarks[17].x

            ) / 5;


          const palmY =

            (

              landmarks[0].y +

              landmarks[5].y +

              landmarks[9].y +

              landmarks[13].y +

              landmarks[17].y

            ) / 5;


          /*
            Mirror X because the webcam
            is mirrored.
          */

          const mirroredX =
            1 -
            palmX;


          targetX =
            mirroredX *
            2 -
            1;


          targetY =
            -(
              palmY *
              2 -
              1
            );


          handDetected =
            true;


          rasengan.visible =
            true;


          status.textContent =
            "RASENGAN ACTIVE";

        }

        else {

          handDetected =
            false;


          rasengan.visible =
            false;


          status.textContent =
            "Show your hand";

        }

      }

    );


    // =========================================================
    // START CAMERA
    // =========================================================

    async function startAR() {

      try {

        startButton.style.display =
          "none";


        loading.style.display =
          "block";


        status.textContent =
          "Requesting camera...";


        /*
          Request mobile front camera.
        */

        const stream =
          await navigator
            .mediaDevices
            .getUserMedia({

              video: {

                facingMode:
                  "user",

                width: {
                  ideal: 1280
                },

                height: {
                  ideal: 720
                }

              },

              audio:
                false

            });


        video.srcObject =
          stream;


        await video.play();


        loading.style.display =
          "none";


        status.textContent =
          "Show your hand";


        /*
          MediaPipe camera loop.
        */

        const mpCamera =
          new Camera(

            video,

            {

              onFrame:
                async () => {

                  await hands.send({

                    image:
                      video

                  });

                },

              width:
                1280,

              height:
                720

            }

          );


        mpCamera.start();

      }

      catch (error) {

        console.error(
          error
        );


        loading.style.display =
          "none";


        startButton.style.display =
          "block";


        status.textContent =
          "Camera error: " +
          error.name;

      }

    }


    startButton.addEventListener(

      "click",

      startAR

    );


    // =========================================================
    // ANIMATION
    // =========================================================

    const clock =
      new THREE.Clock();


    function animate() {

      requestAnimationFrame(
        animate
      );


      const time =
        clock.getElapsedTime();


      // -------------------------------------------------------
      // SMOOTH HAND MOVEMENT
      // -------------------------------------------------------

      if (
        handDetected
      ) {

        currentX +=

          (
            targetX -
            currentX
          ) *
          0.18;


        currentY +=

          (
            targetY -
            currentY
          ) *
          0.18;


        rasengan.position.x =
          currentX;


        rasengan.position.y =
          currentY;


        blueLight.position.x =
          currentX;


        blueLight.position.y =
          currentY;

      }


      // -------------------------------------------------------
      // CORE PULSE
      // -------------------------------------------------------

      const pulse =

        1 +

        Math.sin(
          time * 9
        ) *

        0.10;


      core.scale.set(

        pulse,

        pulse,

        pulse

      );


      // -------------------------------------------------------
      // GLOW PULSE
      // -------------------------------------------------------

      glowLayers.forEach(

        (glow, index) => {

          const glowPulse =

            1 +

            Math.sin(

              time * 5 +
              index

            ) *

            0.08;


          glow.scale.set(

            glowPulse,

            glowPulse,

            glowPulse

          );

        }

      );


      // -------------------------------------------------------
      // ENERGY STREAM ROTATION
      // -------------------------------------------------------

      streamGroups.forEach(

        (stream) => {

          stream.rotation.x +=

            stream.userData
              .speedX;


          stream.rotation.y +=

            stream.userData
              .speedY;


          stream.rotation.z +=

            stream.userData
              .speedZ;

        }

      );


      // -------------------------------------------------------
      // PARTICLE TURBULENCE
      // -------------------------------------------------------

      const positions =

        particleGeometry
          .attributes
          .position
          .array;


      for (
        let i = 0;
        i < particleCount;
        i++
      ) {

        const p =
          particleData[i];


        p.angle +=
          p.speed;


        const turbulence =

          Math.sin(

            time * 5 +
            p.wobble

          ) *

          0.025;


        const radius =

          p.radius +
          turbulence;


        positions[
          i * 3
        ] =

          Math.cos(
            p.angle
          ) *

          radius;


        positions[
          i * 3 + 1
        ] =

          p.height +

          Math.sin(

            time * 4 +
            p.wobble

          ) *

          0.04;


        positions[
          i * 3 + 2
        ] =

          Math.sin(
            p.angle
          ) *

          radius;

      }


      particleGeometry
        .attributes
        .position
        .needsUpdate =
        true;


      // -------------------------------------------------------
      // SPIRAL ROTATION
      // -------------------------------------------------------

      spiralTrails.forEach(

        (spiral) => {

          spiral.rotation.x +=
            spiral.userData.speed;


          spiral.rotation.y +=
            spiral.userData.speed *
            0.7;


          spiral.rotation.z +=
            spiral.userData.speed *
            1.3;

        }

      );


      // -------------------------------------------------------
      // GLOBAL ENERGY ROTATION
      // -------------------------------------------------------

      rasengan.rotation.y +=
        0.003;


      // -------------------------------------------------------
      // DYNAMIC LIGHT
      // -------------------------------------------------------

      blueLight.intensity =

        6 +

        Math.sin(
          time * 8
        ) *

        2;


      // -------------------------------------------------------
      // RENDER
      // -------------------------------------------------------

      renderer.render(

        scene,

        camera

      );

    }


    animate();


    // =========================================================
    // RESIZE
    // =========================================================

    window.addEventListener(

      "resize",

      () => {

        renderer.setSize(

          window.innerWidth,

          window.innerHeight

        );


        renderer.setPixelRatio(

          Math.min(

            window.devicePixelRatio,

            1.5

          )

        );

      }

    );

  </script>

</body>
</html>
