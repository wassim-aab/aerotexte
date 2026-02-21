"name": "Call",
  "type": "object",
  "properties": {
    "contact_id": {
      "type": "string",
      "description": "ID du contact"
    },
    "type": {
      "type": "string",
      "enum": [
        "voice",
        "video"
      ],
      "default": "voice"
    },
    "status": {
      "type": "string",
      "enum": [
        "missed",
        "incoming",
        "outgoing"
      ],
      "default": "outgoing"
    },
    "duration": {
      "type": "number",
      "description": "Dur\u00e9e en secondes"
    }
  },
  "required": [
    "contact_id",
    "type"
  ]
}
