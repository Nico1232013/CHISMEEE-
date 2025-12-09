<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>CHISMEEE!!! Online</title>
<style>
body { font-family: Arial; background:#f6f6f6; margin:0; padding:0;}
header { background:#ff4d6d; color:white; padding:20px; text-align:center; font-size:2rem;}
.container { max-width:600px; margin:20px auto; background:white; padding:20px; border-radius:12px; box-shadow:0 4px 10px rgba(0,0,0,0.1);}
textarea,input{width:100%; padding:10px; margin:10px 0; border-radius:8px; border:1px solid #ccc; resize:none;}
button{padding:10px; background:#ff4d6d; color:white; border:none; border-radius:8px; cursor:pointer; margin-bottom:10px;}
.post{background:#fff0f3; padding:15px; margin-top:20px; border-radius:10px; border-left:5px solid #ff4d6d;}
.comment{background:#e8f8ff; padding:10px; margin-top:10px; border-radius:8px; border-left:4px solid #0096c7;}
</style>
</head>
<body>
<header>CHISMEEE!!! 💬🔥</header>
<div class="container">
<h3>Comparte tu confesión anónima:</h3>
<textarea id="newPost" rows="3" placeholder="Escribe aquí... (todo es anónimo)"></textarea>
<button onclick="addPost()">Publicar</button>
<div id="posts"></div>
</div>
<footer style="text-align:center; margin:20px;">Creado por Nico ✨</footer>

<!-- Firebase -->
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore-compat.js"></script>
<script>
  const firebaseConfig = {
    apiKey: "TU_API_KEY",
    authDomain: "TU_PROYECTO.firebaseapp.com",
    projectId: "TU_PROYECTO",
    storageBucket: "TU_PROYECTO.appspot.com",
    messagingSenderId: "TU_ID",
    appId: "TU_APP_ID"
  };
  firebase.initializeApp(firebaseConfig);
  const db = firebase.firestore();
  const postsDiv = document.getElementById('posts');

  db.collection("posts").orderBy("timestamp","desc").onSnapshot(snapshot=>{
    postsDiv.innerHTML = "";
    snapshot.forEach(doc=>{
      const data = doc.data();
      const post = document.createElement('div');
      post.className = 'post';
      post.innerHTML = `
        <p>${data.text}</p>
        <input type="text" placeholder="Deja un comentario..." class="commentInput" id="c${doc.id}" />
        <button onclick="addComment('${doc.id}')">Responder</button>
        <div id="comments${doc.id}"></div>
      `;
      postsDiv.appendChild(post);

      if(data.comments){
        const commentsDiv = document.getElementById('comments'+doc.id);
        data.comments.forEach(c=>{
          const div = document.createElement('div');
          div.className='comment';
          div.innerText=c;
          commentsDiv.appendChild(div);
        });
      }
    });
  });

  function addPost(){
    const text=document.getElementById('newPost').value.trim();
    if(!text) return;
    db.collection("posts").add({
      text:text,
      comments:[],
      timestamp:firebase.firestore.FieldValue.serverTimestamp()
    });
    document.getElementById('newPost').value='';
  }

  function addComment(id){
    const input=document.getElementById('c'+id);
    const text=input.value.trim();
    if(!text) return;
    const postRef=db.collection("posts").doc(id);
    postRef.update({
      comments:firebase.firestore.FieldValue.arrayUnion(text)
    });
    input.value='';
  }
</script>
</body>
</html>
