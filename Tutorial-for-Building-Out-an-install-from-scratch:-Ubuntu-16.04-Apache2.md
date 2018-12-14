<script type="text/javascript">
//const request = require('request');
const url = 'http://everleaguesapi.azurewebsites.net/api/Auth/';
const errorMessage = "";
//console.log(document.querySelector());
document.querySelector('.submit').addEventListener('click', () => submit() );
let data = {
    userName: "",
    password: "",
    //status: false //default value for authentication
};

function submit() {
    data.userName = document.querySelector('.username').value;
    data.password = document.querySelector('.password').value;
    //console.log(data);
    

    //console.log(handleJWT(getToken()));
    //console.log(getToken());
    console.log(getToken());
    //console.log(x);
    //const x=getToken;
    //console.log(x.code);
    
}



  const getToken = async () => {
    
    const response = await fetch(
        url,
        {
            method: 'POST',
            headers: {
                'Accept': 'text/plain',
                'Content-Type': 'text/json'
            },
            body: JSON.stringify(data)
        }
    );
    //console.log(response);
    const responseJson = await response.json();
    console.log(typeof(response) + '    ' + typeof(responseJson));
    console.log(response.ok);
    //console.log(responseJson);
    //console.log(responseJson.givenName);
    //console.log(responseJson.code);
    setMessage(response.ok);
    handleResult(response.ok);
    return response.ok;
}

function setMessage (ok) {
    if (ok ){
        document.getElementById('message').textContent = 'yes';//TODO
    } else {
        document.getElementById('message').textContent = 'Incorrect user information, please try again.';
    }
}
const handleResult = (ok) => {
    if (ok) {
        window.location.href="https://conference.everleagues.com";
    }
    
    
}

</scirpt>