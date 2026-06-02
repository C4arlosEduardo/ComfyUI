# ComfyUI
Workflows to work


{
  "last_node_id": 10,
  "last_link_id": 12,
  "nodes": [
    {
      "id": 1,
      "type": "CheckpointLoaderSimple",
      "pos": [
        40,
        80
      ],
      "size": [
        315,
        98
      ],
      "flags": {},
      "order": 0,
      "mode": 0,
      "inputs": [],
      "outputs": [
        {
          "name": "MODEL",
          "type": "MODEL",
          "links": [
            1
          ],
          "slot_index": 0
        },
        {
          "name": "CLIP",
          "type": "CLIP",
          "links": [
            2,
            3
          ],
          "slot_index": 1
        },
        {
          "name": "VAE",
          "type": "VAE",
          "links": [
            4,
            8
          ],
          "slot_index": 2
        }
      ],
      "properties": {
        "Node name for S&R": "CheckpointLoaderSimple"
      },
      "widgets_values": [
        "sd_xl_base_1.0_inpainting_0.1.safetensors"
      ]
    },
    {
      "id": 2,
      "type": "LoadImage",
      "pos": [
        40,
        230
      ],
      "size": [
        315,
        314
      ],
      "flags": {},
      "order": 1,
      "mode": 0,
      "inputs": [],
      "outputs": [
        {
          "name": "IMAGE",
          "type": "IMAGE",
          "links": [
            5
          ],
          "slot_index": 0
        },
        {
          "name": "MASK",
          "type": "MASK",
          "links": null,
          "slot_index": 1
        }
      ],
      "properties": {
        "Node name for S&R": "LoadImage"
      },
      "widgets_values": [
        "influencer_foto_base.png",
        "image"
      ]
    },
    {
      "id": 3,
      "type": "LoadImage",
      "pos": [
        40,
        590
      ],
      "size": [
        315,
        314
      ],
      "flags": {},
      "order": 2,
      "mode": 0,
      "inputs": [],
      "outputs": [
        {
          "name": "IMAGE",
          "type": "IMAGE",
          "links": null,
          "slot_index": 0
        },
        {
          "name": "MASK",
          "type": "MASK",
          "links": [
            6
          ],
          "slot_index": 1
        }
      ],
      "properties": {
        "Node name for S&R": "LoadImage"
      },
      "widgets_values": [
        "mascara_roupa_branco.png",
        "image"
      ]
    },
    {
      "id": 4,
      "type": "CLIPTextEncode",
      "pos": [
        405,
        80
      ],
      "size": [
        425,
        170
      ],
      "flags": {},
      "order": 3,
      "mode": 0,
      "inputs": [
        {
          "name": "clip",
          "type": "CLIP",
          "link": 2
        }
      ],
      "outputs": [
        {
          "name": "CONDITIONING",
          "type": "CONDITIONING",
          "links": [
            7
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "CLIPTextEncode"
      },
      "widgets_values": [
        "photo realistic fashion editorial portrait of the same influencer, preserve face identity and hairstyle, wearing an elegant new outfit, natural fabric folds, accurate hands, realistic lighting, seamless clothing fit, high quality, sharp details"
      ]
    },
    {
      "id": 5,
      "type": "CLIPTextEncode",
      "pos": [
        405,
        300
      ],
      "size": [
        425,
        170
      ],
      "flags": {},
      "order": 4,
      "mode": 0,
      "inputs": [
        {
          "name": "clip",
          "type": "CLIP",
          "link": 3
        }
      ],
      "outputs": [
        {
          "name": "CONDITIONING",
          "type": "CONDITIONING",
          "links": [
            9
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "CLIPTextEncode"
      },
      "widgets_values": [
        "different person, changed face, deformed face, bad anatomy, extra limbs, missing fingers, warped hands, blurry, low quality, text, watermark, logo, nudity, lingerie, see-through clothing, explicit, nsfw"
      ]
    },
    {
      "id": 6,
      "type": "VAEEncodeForInpaint",
      "pos": [
        405,
        535
      ],
      "size": [
        315,
        126
      ],
      "flags": {},
      "order": 5,
      "mode": 0,
      "inputs": [
        {
          "name": "pixels",
          "type": "IMAGE",
          "link": 5
        },
        {
          "name": "vae",
          "type": "VAE",
          "link": 4
        },
        {
          "name": "mask",
          "type": "MASK",
          "link": 6
        }
      ],
      "outputs": [
        {
          "name": "LATENT",
          "type": "LATENT",
          "links": [
            10
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "VAEEncodeForInpaint"
      },
      "widgets_values": [
        24
      ]
    },
    {
      "id": 7,
      "type": "KSampler",
      "pos": [
        875,
        155
      ],
      "size": [
        315,
        262
      ],
      "flags": {},
      "order": 6,
      "mode": 0,
      "inputs": [
        {
          "name": "model",
          "type": "MODEL",
          "link": 1
        },
        {
          "name": "positive",
          "type": "CONDITIONING",
          "link": 7
        },
        {
          "name": "negative",
          "type": "CONDITIONING",
          "link": 9
        },
        {
          "name": "latent_image",
          "type": "LATENT",
          "link": 10
        }
      ],
      "outputs": [
        {
          "name": "LATENT",
          "type": "LATENT",
          "links": [
            11
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "KSampler"
      },
      "widgets_values": [
        548327901,
        "randomize",
        30,
        7,
        "dpmpp_2m_sde",
        "karras",
        0.68
      ]
    },
    {
      "id": 8,
      "type": "VAEDecode",
      "pos": [
        1235,
        185
      ],
      "size": [
        210,
        46
      ],
      "flags": {},
      "order": 7,
      "mode": 0,
      "inputs": [
        {
          "name": "samples",
          "type": "LATENT",
          "link": 11
        },
        {
          "name": "vae",
          "type": "VAE",
          "link": 8
        }
      ],
      "outputs": [
        {
          "name": "IMAGE",
          "type": "IMAGE",
          "links": [
            12
          ],
          "slot_index": 0
        }
      ],
      "properties": {
        "Node name for S&R": "VAEDecode"
      }
    },
    {
      "id": 9,
      "type": "SaveImage",
      "pos": [
        1490,
        170
      ],
      "size": [
        315,
        270
      ],
      "flags": {},
      "order": 8,
      "mode": 0,
      "inputs": [
        {
          "name": "images",
          "type": "IMAGE",
          "link": 12
        }
      ],
      "outputs": [],
      "properties": {
        "Node name for S&R": "SaveImage"
      },
      "widgets_values": [
        "influencer_troca_roupa"
      ]
    },
    {
      "id": 10,
      "type": "Note",
      "pos": [
        875,
        470
      ],
      "size": [
        620,
        260
      ],
      "flags": {},
      "order": 9,
      "mode": 0,
      "inputs": [],
      "outputs": [],
      "properties": {
        "text": "COMO USAR:\n1) Coloque a foto da influencer em ComfyUI/input como influencer_foto_base.png.\n2) Crie uma máscara PNG com branco apenas na roupa que será trocada e preto no rosto, cabelo, pele e fundo. Salve como mascara_roupa_branco.png.\n3) Ajuste o prompt positivo para descrever a roupa nova.\n4) Use um checkpoint SDXL inpainting. Se o nome do arquivo for diferente, troque no CheckpointLoaderSimple.\n5) Denoise recomendado: 0.55-0.75. Menor preserva mais a pose/roupa antiga; maior muda mais a roupa."
      },
      "widgets_values": [
        "COMO USAR:\n1) Coloque a foto da influencer em ComfyUI/input como influencer_foto_base.png.\n2) Crie uma máscara PNG com branco apenas na roupa que será trocada e preto no rosto, cabelo, pele e fundo. Salve como mascara_roupa_branco.png.\n3) Ajuste o prompt positivo para descrever a roupa nova.\n4) Use um checkpoint SDXL inpainting. Se o nome do arquivo for diferente, troque no CheckpointLoaderSimple.\n5) Denoise recomendado: 0.55-0.75. Menor preserva mais a pose/roupa antiga; maior muda mais a roupa."
      ]
    }
  ],
  "links": [
    [
      1,
      1,
      0,
      7,
      0,
      "MODEL"
    ],
    [
      2,
      1,
      1,
      4,
      0,
      "CLIP"
    ],
    [
      3,
      1,
      1,
      5,
      0,
      "CLIP"
    ],
    [
      4,
      1,
      2,
      6,
      1,
      "VAE"
    ],
    [
      5,
      2,
      0,
      6,
      0,
      "IMAGE"
    ],
    [
      6,
      3,
      1,
      6,
      2,
      "MASK"
    ],
    [
      7,
      4,
      0,
      7,
      1,
      "CONDITIONING"
    ],
    [
      8,
      1,
      2,
      8,
      1,
      "VAE"
    ],
    [
      9,
      5,
      0,
      7,
      2,
      "CONDITIONING"
    ],
    [
      10,
      6,
      0,
      7,
      3,
      "LATENT"
    ],
    [
      11,
      7,
      0,
      8,
      0,
      "LATENT"
    ],
    [
      12,
      8,
      0,
      9,
      0,
      "IMAGE"
    ]
  ],
  "groups": [],
  "config": {},
  "extra": {
    "workflow_name": "Influencer - Troca de roupa com SDXL Inpainting",
    "description": "Workflow base para trocar roupas preservando identidade, rosto, cabelo e pose por máscara de inpainting.",
    "recommended_model": "SDXL inpainting checkpoint",
    "safety_note": "Use apenas imagens próprias ou com autorização da pessoa retratada."
  },
  "version": 0.4
}
