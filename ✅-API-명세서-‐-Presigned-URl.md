# URL : 카카오톡으로 전달된 url 참고

예제 리액트 코드
```javascript
import logo from "./logo.svg";
import "./App.css";
import { useEffect, useRef, useCallback, useState } from "react";
import axios from "axios";

function App() {
  const inputRef = useRef(null);
  const [imgMeta, setImgMeta] = useState(null);
  const [presignedUrl, setPresignedUrl] = useState("");
  const getPresignedUrl = () => {
    console.log(imgMeta);
    const a = axios
      .post(
        "https://e7wzdis2t1.execute-api.ap-northeast-2.amazonaws.com/prod/presigned",
        {
          fileName: "qwefdsac/" + imgMeta.name,
        }
      )
      .then(async (res) => {
        console.log(res.data);
        const result = await fetch(res.data, {
          method: "PUT",
          body: imgMeta,
          headers: new Headers({
            "Content-Type": imgMeta.type,
          }),
        }).then((res) => {
          // 아래 res에서 저장된 url이 오는 필드를 확인하시고, 해당 필드의 url을 서버로 전송해 주세요
          console.log(res);
        });
      });
  };

  const uploadImageInput = (event) => {
    setImgMeta(event.target.files[0]);
  };

  return (
    <div className="App">
      <h2>Hello world</h2>
      <input
        type="file"
        accept="image/*"
        ref={inputRef}
        onChange={uploadImageInput}
      />
      <button label="이미지 업로드" onClick={getPresignedUrl} />
    </div>
  );
}

export default App;

```