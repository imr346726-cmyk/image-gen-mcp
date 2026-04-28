# Premium Isolated Resource Generator MCP

이 MCP 서버는 특정 심볼(이미지 오브젝트)을 입력받아 프리미엄 3D 스타일의 이미지를 생성하고, 자동으로 배경을 제거하여 투명 PNG 리소스를 만들어주는 도구입니다.

## 주요 기능
- **고품질 프롬프트 자동 생성**: 입력받은 심볼을 바탕으로 개선된 프리미엄 3D 아이소메트릭 프롬프트를 생성합니다.
- **자동 배경 제거**: 생성된 이미지에서 `remove.bg` API를 사용하여 자동으로 배경을 제거합니다.
- **MCP 규격 준수**: Claude 등 MCP를 지원하는 에이전트에서 바로 호출하여 사용할 수 있습니다.

## 설정 방법

### 1. 환경 변수 설정
배경 제거를 위해 `remove.bg` API 키가 필요합니다.
- `REMOVE_BG_API_KEY`: [remove.bg](https://www.remove.bg/api)에서 발급받은 키
- `IMAGE_GEN_API_KEY`: (선택 사항) 이미지 생성 API 키

### 2. 빌드 및 실행
```bash
npm install
npm run build
npm start
```

### 3. MCP 설정 (Claude Desktop 기준)
`claude_desktop_config.json`에 다음 설정을 추가하세요:

```json
{
  "mcpServers": {
    "premium-resource-gen": {
      "command": "node",
      "args": ["/absolute/path/to/image-gen-mcp/dist/index.js"],
      "env": {
        "REMOVE_BG_API_KEY": "YOUR_REMOVE_BG_KEY"
      }
    }
  }
}
```

## 사용 방법
에이전트에게 다음과 같이 요청하세요:
"isolated_resource_gen 도구를 사용해서 '가상화폐 코인' 이미지를 투명 배경으로 만들어줘."

## 라이선스
MIT
