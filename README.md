# checklist.github.io

<!DOCTYPE html>
<html lang="ko"><head><script data-bard-client-injected="true">(function(firebaseConfig, initialAuthToken, appId) {
        window.__firebase_config = firebaseConfig;
        window.__initial_auth_token = initialAuthToken;
        window.__app_id = appId;
            })("\n{\n  \"apiKey\": \"AIzaSyCqyCcs2R2e7AegGjvFAwG98wlamtbHvZY\",\n  \"authDomain\": \"bard-frontend.firebaseapp.com\",\n  \"projectId\": \"bard-frontend\",\n  \"storageBucket\": \"bard-frontend.firebasestorage.app\",\n  \"messagingSenderId\": \"175205271074\",\n  \"appId\": \"1:175205271074:web:2b7bd4d34d33bf38e6ec7b\"\n}\n","eyJhbGciOiJSUzI1NiIsImtpZCI6ImU1MzJlZTE3NDhmMzVlYzA5NDhjNzI4ODgzMWYwYjZmZTU3OThhZWIiLCJ0eXAiOiJKV1QifQ.eyJzdWIiOiJmaXJlYmFzZS1hZG1pbnNkay1mYnN2Y0BiYXJkLWZyb250ZW5kLmlhbS5nc2VydmljZWFjY291bnQuY29tIiwiYXVkIjoiaHR0cHM6Ly9pZGVudGl0eXRvb2xraXQuZ29vZ2xlYXBpcy5jb20vZ29vZ2xlLmlkZW50aXR5LmlkZW50aXR5dG9vbGtpdC52MS5JZGVudGl0eVRvb2xraXQiLCJ1aWQiOiIxMTM2MDI4OTc3OTg3OTY3MjM0MCIsImlzcyI6ImZpcmViYXNlLWFkbWluc2RrLWZic3ZjQGJhcmQtZnJvbnRlbmQuaWFtLmdzZXJ2aWNlYWNjb3VudC5jb20iLCJjbGFpbXMiOnsiYXBwSWQiOiJjXzhkNjRlYTUzN2E2YzdlMGNfNzAzM2YwYjZfY29uc3VtcHRpb25fdHlwZV9tYnRpLmh0bWwtdW5kZWZpbmVkIn0sImV4cCI6MTc5NjYzMzIxMiwiaWF0IjoxNzk2NjI5NjEyLCJhbGciOiJSUzI1NiJ9.pBZwliky3jsqMcniwGFO2WdFYKuiMS8WTn250-4Su2F3nxn04c6cy2poY-lfXcK3uvVVcc8zuTeIZK1ZMScnZ7hRc8MmzYMYYksmm7adPNrbiialvDJB7nFkmku5FKmAXmXYaP8W7xhm359ccAfTGkMwGrpuZZ89v-mM5t_mDdSBvxBQxo7A14LutKjJ3sT-6n_y_NcmHlWVzwAQA_PDPDLLklrHcPxWT9SZjuZCwojhxonmKGJuo2HjQ46DDJLGgI4MVoCiGWnKhC7dH8RBqUiBcP79MhSkDH7wejEHDnpjEM5R-dmbUiy1RnjBLOTSsS-C3ywoGtdbmEXGZgpqhg","c_8d64ea537a6c7e0c_7033f0b6_consumption_type_mbti.html-undefined")</script><script data-bard-client-injected="true">
  document.addEventListener('input', (event) => {
    if (event.target && (event.target.isContentEditable || event.target.hasAttribute('contenteditable'))) {
      const clonedDoc = document.cloneNode(true);
      const injectedScripts = clonedDoc.querySelectorAll('[data-bard-client-injected="true"]');
      injectedScripts.forEach(el => el.remove());
      window.parent.postMessage({
        type: 'inlineEdit',
        html: '<!DOCTYPE html>\n' + clonedDoc.documentElement.outerHTML
      }, '*');
    }
  });
</script><script data-bard-client-injected="true">(function(){'use strict';window.addEventListener("message",a=>{a.data&&a.data.type==="SUPPLEMENTAL_DATA_UPDATE"&&window.dispatchEvent(new CustomEvent("supplementaldataupdate",{detail:a.data.data}))});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const SCROLL_KEYS = new Set([
    'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight',
    ' ', 'Spacebar', 'PageUp', 'PageDown', 'Home', 'End',
  ]);
  const HORIZONTAL_KEYS = new Set(['ArrowLeft', 'ArrowRight']);

  function isTextEntryTarget(target) {
    if (!target) return false;
    const tagName = target.tagName;
    return tagName === 'INPUT' || tagName === 'TEXTAREA' ||
        tagName === 'SELECT' || target.isContentEditable === true;
  }

  // An element absorbs the key only if it both overflows on the axis being
  // scrolled and is configured to scroll on that axis. The cheap dimension
  // test runs first because getComputedStyle forces a style recalc, and this
  // runs on every keypress. Each axis is read from its own longhand: the
  // 'overflow' shorthand serializes as two values when the axes differ, which
  // is the common 'overflow-x: hidden; overflow-y: auto' pane.
  function canScroll(node, horizontal) {
    const overflows = horizontal ? node.scrollWidth > node.clientWidth
                                 : node.scrollHeight > node.clientHeight;
    if (!overflows) return false;
    const style = window.getComputedStyle(node);
    const overflow = horizontal ? style.overflowX : style.overflowY;
    return overflow === 'auto' || overflow === 'scroll';
  }

  // Walks up from the event target so nested scrollers keep their behavior.
  // <body> is included because pages that pin the root height make it the
  // scroll container.
  function hasScrollableAncestor(target, horizontal) {
    let node = target;
    while (node && node !== document.documentElement) {
      if (canScroll(node, horizontal)) return true;
      node = node.parentElement;
    }
    return false;
  }

  function rootCanScroll(horizontal) {
    const scroller = document.scrollingElement || document.documentElement;
    if (!scroller) return false;
    // Tolerate a pixel of rounding so subpixel layouts do not look scrollable.
    return horizontal ? scroller.scrollWidth > window.innerWidth + 1
                      : scroller.scrollHeight > window.innerHeight + 1;
  }

  window.addEventListener('keydown', function(event) {
    if (!SCROLL_KEYS.has(event.key)) return;
    if (event.defaultPrevented) return;
    // Alt and Meta turn arrows into browser history navigation, and Ctrl is
    // reserved for shortcuts, so none of them are scroll intent.
    if (event.altKey || event.metaKey || event.ctrlKey) return;

    const target = event.target;
    if (isTextEntryTarget(target)) return;

    // Anything that can still absorb the scroll gets to keep it.
    const horizontal = HORIZONTAL_KEYS.has(event.key);
    if (rootCanScroll(horizontal)) return;
    if (hasScrollableAncestor(target, horizontal)) return;

    event.preventDefault();
  }, {capture: true, passive: false});
})();</script><script data-bard-client-injected="true">(function() {
  // Ensure this script is executed only once
  if (window.firebaseAuthBridgeScriptLoaded) {
    return;
  }
  window.firebaseAuthBridgeScriptLoaded = true;

  let nextTokenPromiseId = 0;

  // Stores { resolve, reject } for ongoing token requests
  const pendingTokenPromises = {};

  // Listen for messages from the Host Application
  window.addEventListener('message', function(event) {

    const messageData = event.data;

  if (messageData && messageData.type === 'RESOLVE_NEW_FIREBASE_TOKEN') {
      const { success, token, error, promiseId } = messageData ?? {};
      if (pendingTokenPromises[promiseId]) {
        if (success) {
          pendingTokenPromises[promiseId].resolve(token);
        } else {
          pendingTokenPromises[promiseId].reject(new Error(error || 'Token refresh failed from host.'));
        }
        delete pendingTokenPromises[promiseId];
      }
    }
  });

  // Expose a function for the Generated App to request a new Firebase token
  window.requestNewFirebaseToken = function() {
    const currentPromiseId = nextTokenPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingTokenPromises[currentPromiseId] = { resolve, reject };
    });
    if (window.parent && window.parent !== window) {
      window.parent.postMessage({
        type: 'REQUEST_NEW_FIREBASE_TOKEN',
        promiseId: currentPromiseId
      }, '*');
    } else {
      pendingTokenPromises[currentPromiseId].reject(new Error('No parent window to request token from.'));
      delete pendingTokenPromises[currentPromiseId];
    }
    return promise;
  };
})();</script><script data-bard-client-injected="true">
let realOriginalGetUserMedia = null;
if (navigator.mediaDevices && navigator.mediaDevices.getUserMedia) {
  realOriginalGetUserMedia = navigator.mediaDevices.getUserMedia.bind(navigator.mediaDevices);
}

(function() {
  if (navigator.mediaDevices && navigator.mediaDevices.__proto__) {
    try {
      Object.defineProperty(navigator.mediaDevices.__proto__, 'getUserMedia', {
        get: function() {
          return undefined; // Or throw an error
        },
        configurable: false
      });
    } catch (error) {
      console.error("Error defining prototype getter:", error);
    }
  }
})();

(function() {
  const pendingMediaResolvers = {};
  let nextMediaPromiseId = 0;

  function requestMediaPermissions(constraints) {
    const mediaPromiseId = nextMediaPromiseId++;
    const promise = new Promise((resolve, reject) => {
      pendingMediaResolvers[mediaPromiseId] = (granted) => {
        delete pendingMediaResolvers[mediaPromiseId];
        resolve(granted);
      };
    });

    window.parent.postMessage({
      type: 'requestMediaPermission',
      constraints: constraints,
      promiseId: mediaPromiseId,
    }, '*');

    return promise;
  }

  let originalGetUserMedia = realOriginalGetUserMedia;

  function interceptGetUserMedia() {
    if (navigator.mediaDevices) {
      Object.defineProperty(navigator.mediaDevices, 'getUserMedia', {
        value: function(constraints) {
          return requestMediaPermissions(constraints).then((granted) => {
            if (granted) {
              if (originalGetUserMedia) {
                return originalGetUserMedia(constraints);
              } else {
                throw new Error("Original getUserMedia not available.");
              }
            } else {
              throw new DOMException('Permission denied', 'NotAllowedError');
            }
          });
        },
        writable: false,
        configurable: false
      });
    }
  }

  interceptGetUserMedia();

  const observer = new MutationObserver(function(mutationsList, observer) {
    for (const mutation of mutationsList) {
      if (mutation.type === 'reconfigured' && mutation.name === 'getUserMedia' && mutation.object === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'attributes' && mutation.attributeName === 'getUserMedia' && mutation.target === navigator.mediaDevices) {
        interceptGetUserMedia();
      } else if (mutation.type === 'childList' && mutation.addedNodes) {
        mutation.addedNodes.forEach(node => {
          if (node === navigator.mediaDevices) {
            interceptGetUserMedia();
          }
        });
      }
    }
  });

  function interceptSpeechRecognition() {
    if (!window.SpeechRecognition && !window.webkitSpeechRecognition) {
      return;
    }

    const OriginalSpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;

    const SpeechRecognitionWrapper = function(...args) {
      const recognizer = new OriginalSpeechRecognition(...args);
      const originalStart = recognizer.start.bind(recognizer);

      recognizer.start = function() {
        requestMediaPermissions({ audio: true }).then(granted => {
          if (granted) {
            originalStart();
          } else {
            const errorEvent = new SpeechRecognitionErrorEvent('error');
            errorEvent.error = 'not-allowed'; // This is the standard error for permission denial.
            recognizer.dispatchEvent(errorEvent);
          }
        });
      };

      return recognizer;
    };

    SpeechRecognitionWrapper.prototype = OriginalSpeechRecognition.prototype;
    SpeechRecognitionWrapper.prototype.constructor = SpeechRecognitionWrapper;

    if (window.SpeechRecognition) {
      window.SpeechRecognition = SpeechRecognitionWrapper;
    }
    if (window.webkitSpeechRecognition) {
      window.webkitSpeechRecognition = SpeechRecognitionWrapper;
    }
  }

  interceptSpeechRecognition();

  window.addEventListener('message', function(event) {
    if (event.data) {
      if (event.data.type === 'resolveMediaPermission') {
        const { promiseId, granted } = event.data;
        if (pendingMediaResolvers[promiseId]) {
          pendingMediaResolvers[promiseId](granted);
        }
      }
    }
  });

})();</script><script ws-interception-config="{&quot;parentOrigin&quot;:&quot;https://gemini.google.com&quot;,&quot;proxiedDomains&quot;:[]}" data-bard-client-injected="true">(function(){'use strict';var u=typeof Object.defineProperties=="function"?Object.defineProperty:function(b,d,e){if(b==Array.prototype||b==Object.prototype)return b;b[d]=e.value;return b};function v(b){b=["object"==typeof globalThis&&globalThis,b,"object"==typeof window&&window,"object"==typeof self&&self,"object"==typeof global&&global];for(var d=0;d<b.length;++d){var e=b[d];if(e&&e.Math==Math)return e}throw Error("Cannot find global object");}var w=v(this);
function y(b,d){if(d)a:{var e=w;b=b.split(".");for(var h=0;h<b.length-1;h++){var k=b[h];if(!(k in e))break a;e=e[k]}b=b[b.length-1];h=e[b];d=d(h);d!=h&&d!=null&&u(e,b,{configurable:!0,writable:!0,value:d})}}function z(b){function d(h){return b.next(h)}function e(h){return b.throw(h)}return new Promise(function(h,k){function m(n){n.done?h(n.value):Promise.resolve(n.value).then(d,e).then(m,k)}m(b.next())})}y("globalThis",function(b){return b||w});/*

 Copyright The Closure Library Authors.
 SPDX-License-Identifier: Apache-2.0
*/
function A(b,d){function e(){}e.prototype=d.prototype;b.i=d.prototype;b.prototype=new e;b.prototype.constructor=b;b.h=function(h,k,m){for(var n=Array(arguments.length-2),p=2;p<arguments.length;p++)n[p-2]=arguments[p];return d.prototype[k].apply(h,n)}};function B(b,d,e="*"){function h(a){if(typeof a==="string")return F.encode(a).buffer;if(a instanceof ArrayBuffer)return a.slice(0);if(ArrayBuffer.isView(a))return a.buffer.slice(a.byteOffset,a.byteOffset+a.byteLength);throw Error("Invalid data type");}function k(a){a=h(a);var f={type:"send",data:new Uint8Array(a)},g;(g=r)==null||g.postMessage(f,[a])}function m(){if(!r)throw Error("Data port not captured yet.");r.onmessage=a=>{if(a.data.type==="message"){a=new MessageEvent("message",{data:G.decode(a.data.data)});
let f;(f=c.onmessage)==null||f.call(c,a);c.dispatchEvent(a)}}}function n(){if(!t)throw Error("Control port not captured yet.");t.onmessage=a=>{switch(a.data.type){case "open":l=1;var f=new Event("open"),g;(g=c.onopen)==null||g.call(c,f);c.dispatchEvent(f);q.forEach(H=>{k(H)});q=[];break;case "close":g=a.data;l=3;g=new CloseEvent("close",{code:g.code,reason:g.reason,wasClean:g.wasClean});(f=c.onclose)==null||f.call(c,g);c.dispatchEvent(g);break;case "error":l=3;f=new Event("error");let x;(x=c.onerror)==
null||x.call(c,f);c.dispatchEvent(f)}}}function p(a){return z(function*(){var f=new MessageChannel;t=f.port1;var g=new MessageChannel;r=g.port1;n();m();window.parent.postMessage({type:"websocket_open",portOrdering:["control","data"],url:b,protocols:a||[],connectionId:I},e,[f.port2,g.port2])}())}var c=Reflect.construct(EventTarget,[],new.target);c.CONNECTING=0;c.OPEN=1;c.CLOSING=2;c.CLOSED=3;c.url=b;c.binaryType="arraybuffer";c.protocol="";c.extensions="";var l=0,t=null,r=null,q=[],F=new TextEncoder,
G=new TextDecoder;c.onopen=null;c.onmessage=null;c.onclose=null;c.onerror=null;Object.defineProperty(c,"readyState",{get:()=>l,enumerable:!0,configurable:!0});Object.defineProperty(c,"bufferedAmount",{get:()=>{var a=0;q.forEach(f=>{a+=typeof f==="string"?f.length:f.byteLength});return a},enumerable:!0,configurable:!0});var I=function(){var a;return((a=globalThis.crypto)==null?0:a.randomUUID)?globalThis.crypto.randomUUID():"xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx".replace(/[xy]/g,f=>{var g=Math.random()*
16|0;return(f==="x"?g:g&3|8).toString(16)})}();c.send=a=>{if(l===1)a instanceof Blob?a.arrayBuffer().then(f=>{k(f)}):k(a);else if(l===0)if(typeof a==="string")q.push(a);else if(a instanceof ArrayBuffer||ArrayBuffer.isView(a))q.push(h(a));else throw Error("Sending Blob is not supported before the connection is open.");else console.debug("WebSocket send called in CLOSING or CLOSED state; ignored.")};c.close=(a=1E3,f="")=>{if(l!==2&&l!==3){l=2;a={type:"close",code:a,reason:f,wasClean:a===1E3};var g;
(g=t)==null||g.postMessage(a)}};Promise.resolve().then(()=>p(d));return c}A(B,EventTarget);var C=document.currentScript,D=C==null?void 0:C.getAttribute("ws-interception-config");if(!D)throw Error("WebSocket Interceptor: Missing ws-interception-config attribute in the script tag.");var E=JSON.parse(D);if(!E.parentOrigin||typeof E.parentOrigin!=="string")throw Error("WebSocket Interceptor: Invalid parentOrigin in ws-interception-config");
(function(b){var d=Object.getOwnPropertyDescriptor(window,"WebSocket");if(!d||d.writable||d.configurable)d=Object.assign(function(e,h){try{let k=(new URL(e)).hostname;if(b.proxiedDomains.some(m=>k===m||k.endsWith(`.${m}`)))return new B(e,h,b.parentOrigin)}catch(k){throw window.parent.postMessage({type:"websocket_blocked",url:e,reason:"blocked_invalid_url"},b.parentOrigin),new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");}window.parent.postMessage({type:"websocket_blocked",
url:e,reason:"blocked_domain_not_allowlisted"},b.parentOrigin);throw new DOMException(`WebSocket connection to '${e}' is not allowed in Canvas.`,"SecurityError");},{CONNECTING:0,OPEN:1,CLOSING:2,CLOSED:3}),Object.defineProperty(window,"WebSocket",{value:d,writable:!1,configurable:!1})})({proxiedDomains:E.proxiedDomains||[],parentOrigin:E.parentOrigin});}).call(this);
</script><script data-bard-client-injected="true">((function(modelInformation) {
  const originalFetch = window.fetch;
  // TODO: b/421908508 - Move these out of the script and match all generative AI model calls.
  let googleLlmBaseApiUrls = [
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':streamGenerateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.textModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageEditModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.imageTransformModelName + ':generateContent',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predict',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.videoModelName + ':predictLongRunning',
    'https://generativelanguage.googleapis.com/v1beta/models/' + modelInformation.ttsModelName + ':generateContent',
  ];
  modelInformation.deprecatedTextModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
    );
  });
  modelInformation.deprecatedImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predict',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':predictLongRunning',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedGenerateImageModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });
  modelInformation.deprecatedImageTransformModelNames.forEach((modelName) => {
    googleLlmBaseApiUrls.push(
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':generateContent',
      'https://generativelanguage.googleapis.com/v1beta/models/' + modelName + ':streamGenerateContent',
    );
  });

  const pendingFetchResolvers = {};
  let nextPromiseId = 0;

  function handleStringInput(input, optionsArgument) {
    const actualUrl = input;
    const fetchCallArgs = [actualUrl, optionsArgument];
    const effectiveOptions = optionsArgument || {};
    const bodyForApiKeyCheck = effectiveOptions.body;
    const bodyForPostMessage = effectiveOptions.body;
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  function handleRequestInput(input, optionsArgument) {
    const actualUrl = input.url;
    const fetchCallArgs = [input, optionsArgument];
    const effectiveOptions = { method: input.method, headers: new Headers(input.headers) };
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (optionsArgument) {
      if (optionsArgument.method) effectiveOptions.method = optionsArgument.method;
      if (optionsArgument.headers) effectiveOptions.headers = new Headers(optionsArgument.headers);
      if ('body' in optionsArgument) {
        bodyForApiKeyCheck = optionsArgument.body;
        bodyForPostMessage = optionsArgument.body;
      } else {
        bodyForApiKeyCheck = undefined;
        bodyForPostMessage = input.body;
      }
    } else {
      bodyForApiKeyCheck = undefined;
      bodyForPostMessage = input.body;
    }
    return { actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage };
  }

  window.fetch = function(input, optionsArgument) {
    let actualUrl;
    let fetchCallArgs;
    let effectiveOptions = {};
    let bodyForApiKeyCheck;
    let bodyForPostMessage;

    if (typeof input === 'string') {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleStringInput(input, optionsArgument));
    } else if (input instanceof Request) {
      ({actualUrl, fetchCallArgs, effectiveOptions, bodyForApiKeyCheck, bodyForPostMessage} = handleRequestInput(input, optionsArgument));
    } else {
      return originalFetch.apply(window, [input, optionsArgument]);
    }

    effectiveOptions.method = effectiveOptions.method || 'GET';
    if (!effectiveOptions.headers) {
      effectiveOptions.headers = new Headers();
    }


    if (typeof actualUrl === 'string' && googleLlmBaseApiUrls.some((url) => actualUrl.startsWith(url))) {
      let apiKeyIsNull = true;

      const regex = new RegExp("models/([^:]+)");
      const modelNameMatch = actualUrl.match(regex);
      const modelName = modelNameMatch ? modelNameMatch[1] : 'unspecified';


      try {
        const urlObject = new URL(actualUrl);  // Use URL object for robust parsing
        const apiKeyParam = urlObject.searchParams.get('key');
        if (apiKeyParam) {
          apiKeyIsNull = false;
        }
      } catch (e) {
        // Continue checks even if URL parsing fails
      }

      if (apiKeyIsNull && effectiveOptions.headers) {
        const h = new Headers(effectiveOptions.headers);
        const apiKeyHeaderValue = h.get('X-API-Key') || h.get('x-api-key');
        if (apiKeyHeaderValue) {
          apiKeyIsNull = false;
          return originalFetch.apply(window, fetchCallArgs);
        }
      }

      if (apiKeyIsNull && effectiveOptions.method && ['POST', 'PUT', 'PATCH'].includes(effectiveOptions.method.toUpperCase()) && typeof bodyForApiKeyCheck === 'string') {
        try {
          const bodyData = JSON.parse(bodyForApiKeyCheck);
          if (bodyData && bodyData.apiKey) {
            apiKeyIsNull = false;
            return originalFetch.apply(window, fetchCallArgs);
          }
        } catch (e) {
          // Ignore JSON parsing errors
        }
      }

      if(apiKeyIsNull) {
        const promiseId = nextPromiseId++;
        const promise = new Promise((resolve) => {
          pendingFetchResolvers[promiseId] = (resolvedResponse) => {
            delete pendingFetchResolvers[promiseId];
            resolve(resolvedResponse);
          };
        });

        let serializedBodyForPostMessage;
        if (typeof bodyForPostMessage === 'string' || bodyForPostMessage == null) {
            serializedBodyForPostMessage = bodyForPostMessage;
        } else if (bodyForPostMessage instanceof ReadableStream) {
            serializedBodyForPostMessage = null;
        } else {
            try {
                serializedBodyForPostMessage = JSON.stringify(bodyForPostMessage);
            } catch (e) {
                serializedBodyForPostMessage = null;
            }
        }

        const messageOptions = {
            method: effectiveOptions.method,
            headers: Object.fromEntries(new Headers(effectiveOptions.headers).entries()),
            body: serializedBodyForPostMessage
        };

        window.parent.postMessage({
          type: 'requestFetch',
          url: actualUrl,
          modelName: modelName,
          options: messageOptions,
          promiseId: promiseId,
        }, '*');

        return promise;
      }
      return originalFetch.apply(window, fetchCallArgs);
    }
    return originalFetch.apply(window, fetchCallArgs);
  };

  window.addEventListener('message', function(event) {
    if (event.data && event.data.type === 'resolveFetch') {
      const { promiseId, response } = event.data;
      if (pendingFetchResolvers[promiseId]) {
        try {
          const reconstructedResponse = new Response(response.body, {
            status: response.status,
            statusText: response.statusText,
            headers: new Headers(response.headers),
          });
          pendingFetchResolvers[promiseId](reconstructedResponse);
        } catch (error) {
          pendingFetchResolvers[promiseId](new Response(null, { status: 500, statusText: "Interceptor Response Reconstruction Error" }));
        }
      }
    }
  });

}))({"textModelName":"gemini-3-flash-preview","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
  const OVERLAY_SELECTOR =
    'dialog[open], [role="dialog"], [role="alertdialog"], [role="menu"], [role="listbox"], [role="combobox"]';

  function isVisibleOverlay(element) {
    if (element.closest('[hidden], [aria-hidden="true"], [inert]')) {
      return false;
    }
    if (window.getComputedStyle(element).visibility === 'hidden') {
      return false;
    }
    for (let cur = element; cur; cur = cur.parentElement) {
      if (window.getComputedStyle(cur).display === 'none') {
        return false;
      }
    }
    return true;
  }

  function hasOpenOverlay() {
    const candidates = document.querySelectorAll(OVERLAY_SELECTOR);
    for (let i = 0; i < candidates.length; i++) {
      if (isVisibleOverlay(candidates[i])) {
        return true;
      }
    }
    try {
      if (document.querySelector('[popover]:popover-open')) {
        return true;
      }
    } catch (e) {
      // Ignore engines that do not support :popover-open.
    }
    return false;
  }

  function isNonEmptySearchInput(target) {
    return (
      Boolean(target) &&
      target.tagName === 'INPUT' &&
      typeof target.type === 'string' &&
      target.type.toLowerCase() === 'search' &&
      typeof target.value === 'string' &&
      target.value.length > 0
    );
  }

  function shouldIgnoreEscape(event) {
    return (
      event.key !== 'Escape' ||
      event.altKey ||
      event.ctrlKey ||
      event.metaKey ||
      event.shiftKey ||
      event.isComposing ||
      event.repeat ||
      event.keyCode === 229 ||
      isNonEmptySearchInput(event.target)
    );
  }

  let shouldIgnoreCaptureState = false;

  window.addEventListener(
    'keydown',
    function(event) {
      if (event.key === 'Escape') {
        shouldIgnoreCaptureState =
          hasOpenOverlay() || isNonEmptySearchInput(event.target);
      }
    },
    {capture: true},
  );

  window.addEventListener('keydown', function(event) {
    if (
      shouldIgnoreEscape(event) ||
      event.defaultPrevented ||
      shouldIgnoreCaptureState
    ) {
      return;
    }
    const wasBlockedOnCapture = shouldIgnoreCaptureState;
    queueMicrotask(function() {
      if (event.defaultPrevented || wasBlockedOnCapture) {
        return;
      }
      if (window.parent && window.parent !== window) {
        window.parent.postMessage({'type': 'escapeKey'}, '*');
      }
    });
  });
})();</script><script data-bard-client-injected="true">(function() {
  function normalizeSlug(str) {
    try {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^p{L}p{N}s_-]/gu, '')
        .replace(/s+/g, '-');
    } catch (e) {
      return str
        .trim()
        .toLowerCase()
        .replace(/[^a-z0-9s_-]/g, '')
        .replace(/s+/g, '-');
    }
  }

  function findTargetElement(hash) {
    if (!hash || hash === '#') {
      return null;
    }
    const rawId = hash.startsWith('#') ? hash.slice(1) : hash;
    let decodedId = rawId;
    try {
      decodedId = decodeURIComponent(rawId);
    } catch (e) {
      // Ignore URI malformed errors.
    }

    // 1. Direct ID match (raw and decoded).
    let target = document.getElementById(rawId) || document.getElementById(decodedId);
    if (target) {
      return target;
    }

    // 2. Name attribute match (<a name="...">).
    try {
      if (typeof CSS !== 'undefined' && CSS.escape) {
        target =
          document.querySelector('[name="' + CSS.escape(rawId) + '"]') ||
          document.querySelector('[name="' + CSS.escape(decodedId) + '"]');
      } else {
        const namedElements = document.getElementsByName(rawId);
        if (namedElements && namedElements.length > 0) {
          return namedElements[0];
        }
      }
    } catch (e) {
      // Ignore querySelector syntax errors.
    }
    if (target) {
      return target;
    }

    // 3. Match heading text by slug (for Markdown TOCs where headings lack explicit IDs).
    const targetSlug = normalizeSlug(decodedId);
    if (targetSlug) {
      for (const heading of document.querySelectorAll('h1, h2, h3, h4, h5, h6')) {
        if (normalizeSlug(heading.textContent || '') === targetSlug) {
          return heading;
        }
      }
    }

    return null;
  }

  document.addEventListener('click', function(event) {
    const target = event.target;
    const anchor = target && typeof target.closest === 'function' ? target.closest('a') : null;
    if (!anchor) {
      return;
    }

    const href = anchor.getAttribute('href');
    if (
      !href ||
      href.trim().toLowerCase().startsWith('javascript:') ||
      anchor.hasAttribute('download')
    ) {
      return;
    }

    // Check if the link is an in-page hash / anchor link.
    if (href.startsWith('#')) {
      event.preventDefault();
      const targetElement = findTargetElement(href);
      if (targetElement) {
        targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
      }
      return;
    }

    // Check if the URL has the same origin/pathname but with a hash.
    try {
      const url = new URL(anchor.href, window.location.href);
      if (
        url.hash &&
        url.origin === window.location.origin &&
        url.pathname === window.location.pathname
      ) {
        event.preventDefault();
        const targetElement = findTargetElement(url.hash);
        if (targetElement) {
          targetElement.scrollIntoView({behavior: 'smooth', block: 'start'});
        }
        return;
      }
    } catch (e) {
      // Fall through if URL parsing fails.
    }

    // For all external or full navigation links, prevent iframe-level navigation
    // (which breaks in AGSA WebView or sandboxed iframes) and ensure they open
    // safely in a new tab/window.
    if (anchor.target !== '_blank') {
      event.preventDefault();
      window.open(anchor.href, '_blank', 'noopener,noreferrer');
    }
  }, {capture: true});
})();</script><script data-bard-client-injected="true">(function(){'use strict';function a(){window.parent.postMessage({type:"interaction"},"*")}window.addEventListener("click",a,{capture:!0,passive:!0});window.addEventListener("touchstart",a,{capture:!0,passive:!0});window.addEventListener("keydown",a,{capture:!0,passive:!0});}).call(this);
</script><script data-bard-client-injected="true">(function() {
  const originalConsoleLog = console.log;
  const originalConsoleError = console.error;

    /**
   * Normalizes an error event or a promise rejection reason into a structured error object.
   * @param {*} errorEventOrReason The error object or reason.
   * @return {object} Structured error data { message, name, stack }.
   */
  function getErrorObject(errorEventOrReason) {
    if (errorEventOrReason instanceof Error) {
      return {
        message: errorEventOrReason.message,
        name: errorEventOrReason.name,
        stack: errorEventOrReason.stack,
      };
    }
    // Fallback for non-Error objects.
    try {
      return {
        message: JSON.stringify(errorEventOrReason),
        name: 'UnknownErrorType',
        stack: null,
      };
    } catch (e) {
      return {
        message: String(errorEventOrReason),
        name: 'UnknownErrorTypeNonStringifiable',
        stack: null,
      };
    }
  }

  /**
   * Converts an array of arguments (from log/error) into a single string.
   * Handles Error objects specially to include their message and stack.
   * @param {Array<*>} args - Arguments passed to console methods.
   * @return {string} A string representation of the arguments.
   */
  function stringifyArgs(args) {
    return args
      .map((arg) => {
        if (arg instanceof Error) {
          const {message, stack} = arg;
          return `Error: ${message}${stack ? ('\nStack: ' + stack) : ''}`;
        }
        if (typeof arg === 'object' && arg !== null) {
          try {
            return JSON.stringify(arg);
          } catch (error) {
            return '[Circular Object]';
          }
        } else {
          return String(arg);
        }
      })
      .join(' ');
  }

  console.log = function(...args) {
    const logString = stringifyArgs(args);
    window.parent.postMessage({ type: 'log', message: logString }, '*');
    originalConsoleLog.apply(console, args);
  };

  console.error = function(...args) {
    let errorData;
    if (args.length > 0 && args[0] instanceof Error) {
      const err = args[0];
      // If the first arg is an Error, capture its details.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        ...getErrorObject(err),
        rawArgsString: stringifyArgs(args.slice(1)),
        timestamp: new Date().toISOString(),
      };
    } else {
      // If not an Error object, treat all args as a general error message.
      errorData = {
        type: 'error',
        source: 'CONSOLE_ERROR',
        message: stringifyArgs(args),
        name: 'ConsoleLoggedError',
        stack: null,
        timestamp: new Date().toISOString(),
      };
    }
    window.parent.postMessage(errorData, '*');
    originalConsoleError.apply(console, args);
  };

  // Listen for global unhandled synchronous errors.
  window.addEventListener('error', function(event) {
    const errorDetails = event.error ? getErrorObject(event.error) : {
      message: event.message,
      name: 'GlobalError',
      stack: null,
      filename: event.filename,
      lineno: event.lineno,
      colno: event.colno,
    };

    window.parent.postMessage({
      type: 'error',
      source: 'global',
      ...errorDetails,
      message: errorDetails.message || event.message,
      timestamp: new Date().toISOString(),
    }, '*');
  });

  // Listen for unhandled promise rejections (asynchronous errors).
  window.addEventListener('unhandledrejection', function(event) {
    const errorDetails = getErrorObject(event.reason);

    window.parent.postMessage({
      type: 'error',
      source: 'unhandledrejection',
      ...errorDetails,
      message: errorDetails.message || 'Unhandled Promise Rejection',
      timestamp: new Date().toISOString(),
    }, '*');
  });

})();</script>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>나의 소비 유형은 무엇일까?</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js" crossorigin="anonymous"></script>
  <script src="https://unpkg.com/lucide@0.460.0/dist/umd/lucide.min.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.min.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.9.3/dist/confetti.browser.min.js" crossorigin="anonymous"></script>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Noto+Sans+KR:wght@400;500;600;700;800&display=swap');

    body {
      font-family: 'Inter', 'Noto Sans KR', -apple-system, BlinkMacSystemFont, 'Apple SD Gothic Neo', sans-serif;
      background: linear-gradient(160deg, #f0fdfa 0%, #eff6ff 50%, #fefce8 100%);
      min-height: 100vh;
      color: #1e293b;
    }

    .glass-card {
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(203, 213, 225, 0.65);
      box-shadow: 0 10px 30px -10px rgba(15, 23, 42, 0.08);
    }

    .star-btn {
      transition: transform 0.15s ease, background-color 0.15s ease, border-color 0.15s ease;
    }
    .star-btn:hover {
      transform: translateY(-2px);
    }
    .star-btn:active {
      transform: scale(0.96);
    }

    .fade-in {
      animation: fadeIn 0.3s ease-out forwards;
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(8px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .type-pill {
      transition: all 0.2s ease;
    }
    .type-pill:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 16px -4px rgba(15, 23, 42, 0.1);
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.sr-only{position:absolute;width:1px;height:1px;padding:0;margin:-1px;overflow:hidden;clip:rect(0, 0, 0, 0);white-space:nowrap;border-width:0}.pointer-events-none{pointer-events:none}.fixed{position:fixed}.absolute{position:absolute}.relative{position:relative}.sticky{position:sticky}.inset-0{inset:0px}.right-4{right:1rem}.top-0{top:0px}.top-4{top:1rem}.bottom-5{bottom:1.25rem}.left-1\/2{left:50%}.z-30{z-index:30}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.mb-1{margin-bottom:0.25rem}.mb-1\.5{margin-bottom:0.375rem}.mb-2{margin-bottom:0.5rem}.mb-3{margin-bottom:0.75rem}.mb-4{margin-bottom:1rem}.mb-5{margin-bottom:1.25rem}.mt-1{margin-top:0.25rem}.mt-2\.5{margin-top:0.625rem}.mt-3{margin-top:0.75rem}.mt-4{margin-top:1rem}.mt-6{margin-top:1.5rem}.mt-0\.5{margin-top:0.125rem}.block{display:block}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-11{height:2.75rem}.h-2\.5{height:0.625rem}.h-3\.5{height:0.875rem}.h-4{height:1rem}.h-40{height:10rem}.h-5{height:1.25rem}.h-6{height:1.5rem}.h-64{height:16rem}.h-9{height:2.25rem}.h-auto{height:auto}.h-full{height:100%}.h-20{height:5rem}.h-44{height:11rem}.h-14{height:3.5rem}.max-h-\[90vh\]{max-height:90vh}.max-h-\[92vh\]{max-height:92vh}.w-11{width:2.75rem}.w-3\.5{width:0.875rem}.w-4{width:1rem}.w-40{width:10rem}.w-48{width:12rem}.w-5{width:1.25rem}.w-6{width:1.5rem}.w-9{width:2.25rem}.w-full{width:100%}.w-7{width:1.75rem}.w-20{width:5rem}.w-44{width:11rem}.w-14{width:3.5rem}.min-w-0{min-width:0px}.max-w-2xl{max-width:42rem}.max-w-4xl{max-width:56rem}.max-w-full{max-width:100%}.max-w-lg{max-width:32rem}.max-w-md{max-width:28rem}.flex-1{flex:1 1 0%}.shrink-0{flex-shrink:0}.-translate-x-1\/2{--tw-translate-x:-50%;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.translate-y-4{--tw-translate-y:1rem;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.translate-y-0{--tw-translate-y:0px;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-center{align-items:center}.justify-end{justify-content:flex-end}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1{gap:0.25rem}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.gap-6{gap:1.5rem}.space-y-1 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.25rem * var(--tw-space-y-reverse))}.space-y-2 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.5rem * var(--tw-space-y-reverse))}.space-y-2\.5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.625rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.625rem * var(--tw-space-y-reverse))}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.25rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.divide-y > :not([hidden]) ~ :not([hidden]){--tw-divide-y-reverse:0;border-top-width:calc(1px * calc(1 - var(--tw-divide-y-reverse)));border-bottom-width:calc(1px * var(--tw-divide-y-reverse))}.divide-slate-200 > :not([hidden]) ~ :not([hidden]){--tw-divide-opacity:1;border-color:rgb(226 232 240 / var(--tw-divide-opacity, 1))}.overflow-hidden{overflow:hidden}.overflow-y-auto{overflow-y:auto}.truncate{overflow:hidden;text-overflow:ellipsis;white-space:nowrap}.rounded{border-radius:0.25rem}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-xl{border-radius:0.75rem}.rounded-md{border-radius:0.375rem}.border{border-width:1px}.border-2{border-width:2px}.border-b{border-bottom-width:1px}.border-b-2{border-bottom-width:2px}.border-t{border-top-width:1px}.border-dashed{border-style:dashed}.border-amber-100{--tw-border-opacity:1;border-color:rgb(254 243 199 / var(--tw-border-opacity, 1))}.border-amber-200{--tw-border-opacity:1;border-color:rgb(253 230 138 / var(--tw-border-opacity, 1))}.border-amber-200\/70{border-color:rgb(253 230 138 / 0.7)}.border-emerald-200\/70{border-color:rgb(167 243 208 / 0.7)}.border-indigo-200{--tw-border-opacity:1;border-color:rgb(199 210 254 / var(--tw-border-opacity, 1))}.border-rose-200{--tw-border-opacity:1;border-color:rgb(254 205 211 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-200\/70{border-color:rgb(226 232 240 / 0.7)}.border-slate-300{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.border-teal-100{--tw-border-opacity:1;border-color:rgb(204 251 241 / var(--tw-border-opacity, 1))}.border-teal-200{--tw-border-opacity:1;border-color:rgb(153 246 228 / var(--tw-border-opacity, 1))}.border-teal-300{--tw-border-opacity:1;border-color:rgb(94 234 212 / var(--tw-border-opacity, 1))}.border-teal-400{--tw-border-opacity:1;border-color:rgb(45 212 191 / var(--tw-border-opacity, 1))}.border-blue-200{--tw-border-opacity:1;border-color:rgb(191 219 254 / var(--tw-border-opacity, 1))}.border-emerald-200{--tw-border-opacity:1;border-color:rgb(167 243 208 / var(--tw-border-opacity, 1))}.border-pink-200{--tw-border-opacity:1;border-color:rgb(251 207 232 / var(--tw-border-opacity, 1))}.border-sky-200{--tw-border-opacity:1;border-color:rgb(186 230 253 / var(--tw-border-opacity, 1))}.border-violet-200{--tw-border-opacity:1;border-color:rgb(221 214 254 / var(--tw-border-opacity, 1))}.bg-amber-50{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.bg-amber-50\/70{background-color:rgb(255 251 235 / 0.7)}.bg-amber-50\/80{background-color:rgb(255 251 235 / 0.8)}.bg-emerald-50\/70{background-color:rgb(236 253 245 / 0.7)}.bg-indigo-50{--tw-bg-opacity:1;background-color:rgb(238 242 255 / var(--tw-bg-opacity, 1))}.bg-rose-50{--tw-bg-opacity:1;background-color:rgb(255 241 242 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-800{--tw-bg-opacity:1;background-color:rgb(30 41 59 / var(--tw-bg-opacity, 1))}.bg-slate-900\/50{background-color:rgb(15 23 42 / 0.5)}.bg-teal-100{--tw-bg-opacity:1;background-color:rgb(204 251 241 / var(--tw-bg-opacity, 1))}.bg-teal-50{--tw-bg-opacity:1;background-color:rgb(240 253 250 / var(--tw-bg-opacity, 1))}.bg-teal-50\/40{background-color:rgb(240 253 250 / 0.4)}.bg-teal-600{--tw-bg-opacity:1;background-color:rgb(13 148 136 / var(--tw-bg-opacity, 1))}.bg-teal-700{--tw-bg-opacity:1;background-color:rgb(15 118 110 / var(--tw-bg-opacity, 1))}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-white\/85{background-color:rgb(255 255 255 / 0.85)}.bg-slate-900{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.bg-blue-50{--tw-bg-opacity:1;background-color:rgb(239 246 255 / var(--tw-bg-opacity, 1))}.bg-emerald-50{--tw-bg-opacity:1;background-color:rgb(236 253 245 / var(--tw-bg-opacity, 1))}.bg-pink-50{--tw-bg-opacity:1;background-color:rgb(253 242 248 / var(--tw-bg-opacity, 1))}.bg-sky-50{--tw-bg-opacity:1;background-color:rgb(240 249 255 / var(--tw-bg-opacity, 1))}.bg-violet-50{--tw-bg-opacity:1;background-color:rgb(245 243 255 / var(--tw-bg-opacity, 1))}.bg-amber-100{--tw-bg-opacity:1;background-color:rgb(254 243 199 / var(--tw-bg-opacity, 1))}.bg-blue-100{--tw-bg-opacity:1;background-color:rgb(219 234 254 / var(--tw-bg-opacity, 1))}.bg-emerald-100{--tw-bg-opacity:1;background-color:rgb(209 250 229 / var(--tw-bg-opacity, 1))}.bg-pink-100{--tw-bg-opacity:1;background-color:rgb(252 231 243 / var(--tw-bg-opacity, 1))}.bg-sky-100{--tw-bg-opacity:1;background-color:rgb(224 242 254 / var(--tw-bg-opacity, 1))}.bg-violet-100{--tw-bg-opacity:1;background-color:rgb(237 233 254 / var(--tw-bg-opacity, 1))}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.bg-gradient-to-r{background-image:linear-gradient(to right, var(--tw-gradient-stops))}.from-teal-50\/60{--tw-gradient-from:rgb(240 253 250 / 0.6) var(--tw-gradient-from-position);--tw-gradient-to:rgb(240 253 250 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.from-teal-500{--tw-gradient-from:#14b8a6 var(--tw-gradient-from-position);--tw-gradient-to:rgb(20 184 166 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.to-emerald-400{--tw-gradient-to:#34d399 var(--tw-gradient-to-position)}.to-white{--tw-gradient-to:#fff var(--tw-gradient-to-position)}.fill-amber-400{fill:#fbbf24}.p-2{padding:0.5rem}.p-3{padding:0.75rem}.p-3\.5{padding:0.875rem}.p-4{padding:1rem}.p-5{padding:1.25rem}.p-6{padding:1.5rem}.px-1{padding-left:0.25rem;padding-right:0.25rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-1\.5{padding-top:0.375rem;padding-bottom:0.375rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-6{padding-top:1.5rem;padding-bottom:1.5rem}.pt-1{padding-top:0.25rem}.pt-2{padding-top:0.5rem}.pt-3{padding-top:0.75rem}.text-left{text-align:left}.text-center{text-align:center}.text-right{text-align:right}.font-mono{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace}.text-2xl{font-size:1.5rem;line-height:2rem}.text-\[11px\]{font-size:11px}.text-base{font-size:1rem;line-height:1.5rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xs{font-size:0.75rem;line-height:1rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-medium{font-weight:500}.font-semibold{font-weight:600}.leading-relaxed{line-height:1.625}.leading-snug{line-height:1.375}.tracking-tight{letter-spacing:-0.025em}.tracking-wider{letter-spacing:0.05em}.text-amber-500{--tw-text-opacity:1;color:rgb(245 158 11 / var(--tw-text-opacity, 1))}.text-amber-600{--tw-text-opacity:1;color:rgb(217 119 6 / var(--tw-text-opacity, 1))}.text-amber-800{--tw-text-opacity:1;color:rgb(146 64 14 / var(--tw-text-opacity, 1))}.text-amber-900{--tw-text-opacity:1;color:rgb(120 53 15 / var(--tw-text-opacity, 1))}.text-amber-950{--tw-text-opacity:1;color:rgb(69 26 3 / var(--tw-text-opacity, 1))}.text-emerald-600{--tw-text-opacity:1;color:rgb(5 150 105 / var(--tw-text-opacity, 1))}.text-emerald-800{--tw-text-opacity:1;color:rgb(6 95 70 / var(--tw-text-opacity, 1))}.text-emerald-900{--tw-text-opacity:1;color:rgb(6 78 59 / var(--tw-text-opacity, 1))}.text-indigo-700{--tw-text-opacity:1;color:rgb(67 56 202 / var(--tw-text-opacity, 1))}.text-rose-600{--tw-text-opacity:1;color:rgb(225 29 72 / var(--tw-text-opacity, 1))}.text-rose-700{--tw-text-opacity:1;color:rgb(190 18 60 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-teal-600{--tw-text-opacity:1;color:rgb(13 148 136 / var(--tw-text-opacity, 1))}.text-teal-700{--tw-text-opacity:1;color:rgb(15 118 110 / var(--tw-text-opacity, 1))}.text-teal-900{--tw-text-opacity:1;color:rgb(19 78 74 / var(--tw-text-opacity, 1))}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.text-amber-700{--tw-text-opacity:1;color:rgb(180 83 9 / var(--tw-text-opacity, 1))}.text-blue-700{--tw-text-opacity:1;color:rgb(29 78 216 / var(--tw-text-opacity, 1))}.text-emerald-700{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.text-pink-700{--tw-text-opacity:1;color:rgb(190 24 93 / var(--tw-text-opacity, 1))}.text-sky-700{--tw-text-opacity:1;color:rgb(3 105 161 / var(--tw-text-opacity, 1))}.text-violet-700{--tw-text-opacity:1;color:rgb(109 40 217 / var(--tw-text-opacity, 1))}.text-blue-800{--tw-text-opacity:1;color:rgb(30 64 175 / var(--tw-text-opacity, 1))}.text-pink-800{--tw-text-opacity:1;color:rgb(157 23 77 / var(--tw-text-opacity, 1))}.text-sky-800{--tw-text-opacity:1;color:rgb(7 89 133 / var(--tw-text-opacity, 1))}.text-violet-800{--tw-text-opacity:1;color:rgb(91 33 182 / var(--tw-text-opacity, 1))}.underline{-webkit-text-decoration-line:underline;text-decoration-line:underline}.antialiased{-webkit-font-smoothing:antialiased;-moz-osx-font-smoothing:grayscale}.opacity-0{opacity:0}.opacity-100{opacity:1}.shadow-2xl{--tw-shadow:0 25px 50px -12px rgb(0 0 0 / 0.25);--tw-shadow-colored:0 25px 50px -12px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-inner{--tw-shadow:inset 0 2px 4px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:inset 0 2px 4px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-teal-600\/20{--tw-shadow-color:rgb(13 148 136 / 0.2);--tw-shadow:var(--tw-shadow-colored)}.drop-shadow-sm{--tw-drop-shadow:drop-shadow(0 1px 1px rgb(0 0 0 / 0.05));filter:var(--tw-blur) var(--tw-brightness) var(--tw-contrast) var(--tw-grayscale) var(--tw-hue-rotate) var(--tw-invert) var(--tw-saturate) var(--tw-sepia) var(--tw-drop-shadow)}.backdrop-blur-md{--tw-backdrop-blur:blur(12px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.backdrop-blur-sm{--tw-backdrop-blur:blur(4px);-webkit-backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia);backdrop-filter:var(--tw-backdrop-blur) var(--tw-backdrop-brightness) var(--tw-backdrop-contrast) var(--tw-backdrop-grayscale) var(--tw-backdrop-hue-rotate) var(--tw-backdrop-invert) var(--tw-backdrop-opacity) var(--tw-backdrop-saturate) var(--tw-backdrop-sepia)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-300{transition-duration:300ms}.selection\:bg-teal-200 *::selection{--tw-bg-opacity:1;background-color:rgb(153 246 228 / var(--tw-bg-opacity, 1))}.selection\:text-teal-900 *::selection{--tw-text-opacity:1;color:rgb(19 78 74 / var(--tw-text-opacity, 1))}.selection\:bg-teal-200::selection{--tw-bg-opacity:1;background-color:rgb(153 246 228 / var(--tw-bg-opacity, 1))}.selection\:text-teal-900::selection{--tw-text-opacity:1;color:rgb(19 78 74 / var(--tw-text-opacity, 1))}.placeholder\:text-slate-400::placeholder{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.hover\:bg-indigo-100:hover{--tw-bg-opacity:1;background-color:rgb(224 231 255 / var(--tw-bg-opacity, 1))}.hover\:bg-rose-100:hover{--tw-bg-opacity:1;background-color:rgb(255 228 230 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-100:hover{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-50:hover{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-900:hover{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.hover\:bg-teal-100:hover{--tw-bg-opacity:1;background-color:rgb(204 251 241 / var(--tw-bg-opacity, 1))}.hover\:bg-teal-50:hover{--tw-bg-opacity:1;background-color:rgb(240 253 250 / var(--tw-bg-opacity, 1))}.hover\:bg-teal-700:hover{--tw-bg-opacity:1;background-color:rgb(15 118 110 / var(--tw-bg-opacity, 1))}.hover\:text-slate-700:hover{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.hover\:text-teal-900:hover{--tw-text-opacity:1;color:rgb(19 78 74 / var(--tw-text-opacity, 1))}.focus\:border-teal-500:focus{--tw-border-opacity:1;border-color:rgb(20 184 166 / var(--tw-border-opacity, 1))}.focus\:outline-none:focus{outline:2px solid transparent;outline-offset:2px}.focus\:ring-2:focus{--tw-ring-offset-shadow:var(--tw-ring-inset) 0 0 0 var(--tw-ring-offset-width) var(--tw-ring-offset-color);--tw-ring-shadow:var(--tw-ring-inset) 0 0 0 calc(2px + var(--tw-ring-offset-width)) var(--tw-ring-color);box-shadow:var(--tw-ring-offset-shadow), var(--tw-ring-shadow), var(--tw-shadow, 0 0 #0000)}.focus\:ring-teal-200:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(153 246 228 / var(--tw-ring-opacity, 1))}.active\:scale-\[0\.98\]:active{--tw-scale-x:0.98;--tw-scale-y:0.98;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.disabled\:opacity-40:disabled{opacity:0.4}@media (min-width: 640px){.sm\:inline{display:inline}.sm\:h-48{height:12rem}.sm\:w-48{width:12rem}.sm\:w-56{width:14rem}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.sm\:grid-cols-4{grid-template-columns:repeat(4, minmax(0, 1fr))}.sm\:flex-row{flex-direction:row}.sm\:items-center{align-items:center}.sm\:justify-between{justify-content:space-between}.sm\:gap-2{gap:0.5rem}.sm\:p-6{padding:1.5rem}.sm\:p-7{padding:1.75rem}.sm\:p-8{padding:2rem}.sm\:px-3{padding-left:0.75rem;padding-right:0.75rem}.sm\:py-8{padding-top:2rem;padding-bottom:2rem}.sm\:text-3xl{font-size:1.875rem;line-height:2.25rem}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}.sm\:text-xl{font-size:1.25rem;line-height:1.75rem}}@media (min-width: 768px){.md\:col-span-2{grid-column:span 2 / span 2}.md\:grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.md\:flex-row{flex-direction:row}.md\:justify-start{justify-content:flex-start}.md\:text-left{text-align:left}}</style></head>
<body class="antialiased selection:bg-teal-200 selection:text-teal-900">
  <!-- Top Navigation -->
  <header class="sticky top-0 z-30 border-b border-teal-100 bg-white/85 backdrop-blur-md">
    <div class="mx-auto flex max-w-4xl items-center justify-between px-4 py-3">
      <button id="nav-home-btn" class="flex items-center gap-2 text-left focus:outline-none">
        <span class="flex h-9 w-9 items-center justify-center rounded-xl bg-teal-600 text-white shadow-sm">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="sparkles" class="lucide lucide-sparkles h-5 w-5"><path d="M9.937 15.5A2 2 0 0 0 8.5 14.063l-6.135-1.582a.5.5 0 0 1 0-.962L8.5 9.936A2 2 0 0 0 9.937 8.5l1.582-6.135a.5.5 0 0 1 .963 0L14.063 8.5A2 2 0 0 0 15.5 9.937l6.135 1.581a.5.5 0 0 1 0 .964L15.5 14.063a2 2 0 0 0-1.437 1.437l-1.582 6.135a.5.5 0 0 1-.963 0z"></path><path d="M20 3v4"></path><path d="M22 5h-4"></path><path d="M4 17v2"></path><path d="M5 18H3"></path></svg>
        </span>
        <div>
          <p id="header-subtitle" class="text-xs font-semibold tracking-tight text-teal-600">IV. 합리적인 소비생활</p>
          <h1 id="header-title" class="text-sm font-extrabold text-slate-800 sm:text-base">나의 소비 유형은 무엇일까?</h1>
        </div>
      </button>

      <nav class="flex items-center gap-1 sm:gap-2">
        <button id="nav-quiz-btn" class="nav-tab rounded-lg px-2.5 py-1.5 text-xs font-semibold transition sm:px-3 sm:text-sm bg-teal-50 text-teal-700">
          체크리스트
        </button>
        <button id="nav-class-btn" class="nav-tab rounded-lg px-2.5 py-1.5 text-xs font-semibold transition sm:px-3 sm:text-sm text-slate-600 hover:bg-slate-100">
          우리 학급 결과
        </button>
        <button id="nav-edit-btn" class="flex items-center gap-1 rounded-lg border border-slate-200 bg-white px-2 py-1.5 text-xs font-semibold text-slate-700 shadow-sm transition hover:bg-slate-50 sm:px-3 sm:text-sm" title="제목, 문항, 유형 설명 수정">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="sliders-horizontal" class="lucide lucide-sliders-horizontal h-4 w-4"><line x1="21" x2="14" y1="4" y2="4"></line><line x1="10" x2="3" y1="4" y2="4"></line><line x1="21" x2="12" y1="12" y2="12"></line><line x1="8" x2="3" y1="12" y2="12"></line><line x1="21" x2="16" y1="20" y2="20"></line><line x1="12" x2="3" y1="20" y2="20"></line><line x1="14" x2="14" y1="2" y2="6"></line><line x1="8" x2="8" y1="10" y2="14"></line><line x1="16" x2="16" y1="18" y2="22"></line></svg>
          <span class="hidden sm:inline">세부 수정</span>
        </button>
        <button id="nav-qr-btn" class="flex items-center gap-1 rounded-lg border border-teal-200 bg-white px-2 py-1.5 text-xs font-semibold text-teal-700 shadow-sm transition hover:bg-teal-50 sm:px-3 sm:text-sm">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="qr-code" class="lucide lucide-qr-code h-4 w-4"><rect width="5" height="5" x="3" y="3" rx="1"></rect><rect width="5" height="5" x="16" y="3" rx="1"></rect><rect width="5" height="5" x="3" y="16" rx="1"></rect><path d="M21 16h-3a2 2 0 0 0-2 2v3"></path><path d="M21 21v.01"></path><path d="M12 7v3a2 2 0 0 1-2 2H7"></path><path d="M3 12h.01"></path><path d="M12 3h.01"></path><path d="M12 16v.01"></path><path d="M16 12h1"></path><path d="M21 12v.01"></path><path d="M12 21v-1"></path></svg>
          <span class="hidden sm:inline">QR 접속</span>
        </button>
      </nav>
    </div>
  </header>

  <main class="mx-auto max-w-4xl px-4 py-6 sm:py-8">
    <!-- VIEW 1: INTRO -->
    <section id="view-intro" class="fade-in space-y-6">
      <div class="glass-card overflow-hidden rounded-3xl p-6 sm:p-8">
        <div class="flex flex-col items-center gap-6 md:flex-row">
          <div class="flex-1 space-y-4 text-center md:text-left">
            <div class="inline-flex items-center gap-1.5 rounded-full bg-teal-50 px-3 py-1 text-xs font-bold text-teal-700 border border-teal-200">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="clipboard-check" class="lucide lucide-clipboard-check h-3.5 w-3.5"><rect width="8" height="4" x="8" y="2" rx="1" ry="1"></rect><path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"></path><path d="m9 14 2 2 4-4"></path></svg>
              총 15문항 · 약 2분 소요 · MBTI 스타일 결과
            </div>
            <h2 id="intro-title" class="text-2xl font-extrabold tracking-tight text-slate-900 sm:text-3xl">나의 소비 유형은 무엇일까?</h2>
            <p id="intro-desc" class="text-sm leading-relaxed text-slate-600 sm:text-base">평소 물건을 고르고 용돈을 쓸 때 나의 모습은 어떤가요? 15가지 질문에 별(1~4개)로 답하면, 나의 소비 성향을 확인할 수 있어요!</p>

            <!-- Star Scale Guide (Inspired by attached textbook table) -->
            <div class="rounded-2xl border border-amber-200 bg-amber-50/70 p-3.5 text-left">
              <p class="mb-2 text-xs font-bold text-amber-800 flex items-center gap-1.5">
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="star" class="lucide lucide-star h-3.5 w-3.5 fill-amber-400 text-amber-500"><path d="M11.525 2.295a.53.53 0 0 1 .95 0l2.31 4.679a2.123 2.123 0 0 0 1.595 1.16l5.166.756a.53.53 0 0 1 .294.904l-3.736 3.638a2.123 2.123 0 0 0-.611 1.878l.882 5.14a.53.53 0 0 1-.771.56l-4.618-2.428a2.122 2.122 0 0 0-1.973 0L6.396 21.01a.53.53 0 0 1-.77-.56l.881-5.139a2.122 2.122 0 0 0-.611-1.879L2.16 9.795a.53.53 0 0 1 .294-.906l5.165-.755a2.122 2.122 0 0 0 1.597-1.16z"></path></svg>
                별점 평가 기준 (나의 소비 경향)
              </p>
              <div id="star-guide-grid" class="grid grid-cols-2 gap-2 text-xs text-slate-700 sm:grid-cols-4">
          <div class="rounded-lg bg-white px-2.5 py-1.5 border border-amber-100">
            <span class="font-bold text-amber-500">★☆☆☆</span> 전혀 아님
          </div>
        
          <div class="rounded-lg bg-white px-2.5 py-1.5 border border-amber-100">
            <span class="font-bold text-amber-500">★★☆☆</span> 가끔 그럼
          </div>
        
          <div class="rounded-lg bg-white px-2.5 py-1.5 border border-amber-100">
            <span class="font-bold text-amber-500">★★★☆</span> 자주 그럼
          </div>
        
          <div class="rounded-lg bg-white px-2.5 py-1.5 border border-amber-100">
            <span class="font-bold text-amber-500">★★★★</span> 항상 그럼
          </div>
        </div>
            </div>

            <div class="flex flex-col gap-3 pt-2 sm:flex-row sm:items-center">
              <div class="flex-1">
                <label for="student-name-input" class="sr-only">이름 또는 별명 (선택)</label>
                <input id="student-name-input" type="text" maxlength="12" placeholder="이름 또는 별명 입력 (예: 2학년 김민준)" class="w-full rounded-xl border border-slate-300 bg-white px-4 py-3 text-sm font-medium text-slate-800 placeholder:text-slate-400 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200">
              </div>
              <button id="start-quiz-btn" class="inline-flex items-center justify-center gap-2 rounded-xl bg-teal-600 px-6 py-3 text-sm font-bold text-white shadow-md shadow-teal-600/20 transition hover:bg-teal-700 active:scale-[0.98] sm:text-base">
                테스트 시작하기
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="arrow-right" class="lucide lucide-arrow-right h-4 w-4"><path d="M5 12h14"></path><path d="m12 5 7 7-7 7"></path></svg>
              </button>
            </div>
          </div>

          <!-- Hero Illustration -->
          <div class="w-48 shrink-0 sm:w-56">
            <svg viewBox="0 0 240 240" class="w-full h-auto drop-shadow-sm" aria-hidden="true">
              <circle cx="120" cy="120" r="106" fill="#ccfbf1" opacity="0.7"></circle>
              <circle cx="120" cy="120" r="84" fill="#ffffff"></circle>
              <!-- Shopping bag character -->
              <path d="M78 88 C78 62, 162 62, 162 88" fill="none" stroke="#0d9488" stroke-width="8" stroke-linecap="round"></path>
              <rect x="64" y="88" width="112" height="104" rx="20" fill="#14b8a6"></rect>
              <rect x="74" y="98" width="92" height="84" rx="14" fill="#2dd4bf" opacity="0.45"></rect>
              <!-- Cute eyes and smile -->
              <circle cx="98" cy="130" r="6" fill="#0f172a"></circle>
              <circle cx="142" cy="130" r="6" fill="#0f172a"></circle>
              <circle cx="96" cy="128" r="2" fill="#ffffff"></circle>
              <circle cx="140" cy="128" r="2" fill="#ffffff"></circle>
              <path d="M108 146 Q120 158 132 146" fill="none" stroke="#0f172a" stroke-width="4.5" stroke-linecap="round"></path>
              <!-- Floating stars -->
              <path d="M44 74 L48 84 L58 84 L50 90 L53 100 L44 94 L35 100 L38 90 L30 84 L40 84 Z" fill="#f59e0b"></path>
              <path d="M196 58 L199 66 L207 66 L201 71 L203 79 L196 74 L189 79 L191 71 L185 66 L193 66 Z" fill="#f59e0b"></path>
              <circle cx="192" cy="168" r="10" fill="#fde047"></circle>
            </svg>
          </div>
        </div>
      </div>

      <!-- 6 Types Preview Strip -->
      <div class="glass-card rounded-3xl p-5 sm:p-6">
        <div class="mb-4 flex items-center justify-between">
          <h3 class="text-sm font-bold text-slate-800 sm:text-base">어떤 소비 유형들이 있을까? (6가지 유형)</h3>
          <span class="text-xs font-medium text-slate-500">클릭해서 미리 볼 수 있어요</span>
        </div>
        <div id="intro-types-grid" class="grid grid-cols-2 gap-2.5 sm:grid-cols-3">
          <button data-type-id="together" class="intro-type-card type-pill flex items-center gap-3 rounded-2xl border border-blue-200 bg-blue-50 p-3 text-left">
            <div class="h-11 w-11 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#dbeafe"></circle><circle cx="45" cy="54" r="18" fill="#3b82f6"></circle><circle cx="77" cy="58" r="16" fill="#60a5fa"></circle><circle cx="40" cy="51" r="2.5" fill="#fff"></circle><circle cx="50" cy="51" r="2.5" fill="#fff"></circle><path d="M40 59 Q45 64 50 59" stroke="#fff" stroke-width="2.5" fill="none" stroke-linecap="round"></path><circle cx="73" cy="55" r="2.3" fill="#fff"></circle><circle cx="81" cy="55" r="2.3" fill="#fff"></circle><path d="M72 63 Q77 67 82 63" stroke="#fff" stroke-width="2.3" fill="none" stroke-linecap="round"></path><path d="M55 30 L58 24 L61 30 L67 33 L61 36 L58 42 L55 36 L49 33 Z" fill="#f59e0b"></path></svg></div>
            <div class="min-w-0">
              <p class="text-xs font-extrabold text-blue-700 truncate">함께 발견형</p>
              <p class="text-[11px] text-slate-600 truncate">#인싸템레이더</p>
            </div>
          </button>
        
          <button data-type-id="abundant" class="intro-type-card type-pill flex items-center gap-3 rounded-2xl border border-amber-200 bg-amber-50 p-3 text-left">
            <div class="h-11 w-11 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#fef3c7"></circle><rect x="30" y="42" width="60" height="48" rx="14" fill="#f59e0b"></rect><path d="M42 42 C42 28, 78 28, 78 42" stroke="#d97706" stroke-width="5" fill="none"></path><circle cx="49" cy="62" r="3" fill="#fff"></circle><circle cx="71" cy="62" r="3" fill="#fff"></circle><path d="M52 72 Q60 79 68 72" stroke="#fff" stroke-width="3" fill="none" stroke-linecap="round"></path><circle cx="88" cy="34" r="8" fill="#fbbf24"></circle></svg></div>
            <div class="min-w-0">
              <p class="text-xs font-extrabold text-amber-700 truncate">넉넉한 만족형</p>
              <p class="text-[11px] text-slate-600 truncate">#오늘의행복</p>
            </div>
          </button>
        
          <button data-type-id="impulse" class="intro-type-card type-pill flex items-center gap-3 rounded-2xl border border-pink-200 bg-pink-50 p-3 text-left">
            <div class="h-11 w-11 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#fce7f3"></circle><path d="M60 28 L68 48 L90 50 L73 64 L78 86 L60 74 L42 86 L47 64 L30 50 L52 48 Z" fill="#ec4899"></path><circle cx="53" cy="57" r="2.8" fill="#fff"></circle><circle cx="67" cy="57" r="2.8" fill="#fff"></circle><path d="M55 66 Q60 70 65 66" stroke="#fff" stroke-width="2.5" fill="none" stroke-linecap="round"></path></svg></div>
            <div class="min-w-0">
              <p class="text-xs font-extrabold text-pink-700 truncate">설렘 선택형</p>
              <p class="text-[11px] text-slate-600 truncate">#첫눈에반함</p>
            </div>
          </button>
        
          <button data-type-id="express" class="intro-type-card type-pill flex items-center gap-3 rounded-2xl border border-violet-200 bg-violet-50 p-3 text-left">
            <div class="h-11 w-11 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#ede9fe"></circle><rect x="34" y="34" width="52" height="52" rx="18" fill="#8b5cf6"></rect><path d="M40 46 L50 38 L60 46 L70 38 L80 46" stroke="#fde047" stroke-width="3.5" fill="none" stroke-linecap="round" stroke-linejoin="round"></path><circle cx="50" cy="62" r="3" fill="#fff"></circle><circle cx="70" cy="62" r="3" fill="#fff"></circle><path d="M53 72 Q60 77 67 72" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"></path></svg></div>
            <div class="min-w-0">
              <p class="text-xs font-extrabold text-violet-700 truncate">나다움 표현형</p>
              <p class="text-[11px] text-slate-600 truncate">#취향확실</p>
            </div>
          </button>
        
          <button data-type-id="value" class="intro-type-card type-pill flex items-center gap-3 rounded-2xl border border-emerald-200 bg-emerald-50 p-3 text-left">
            <div class="h-11 w-11 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#d1fae5"></circle><circle cx="60" cy="62" r="30" fill="#10b981"></circle><path d="M60 32 C60 22, 76 20, 78 30 C70 36, 62 35, 60 32 Z" fill="#059669"></path><circle cx="50" cy="60" r="3" fill="#fff"></circle><circle cx="70" cy="60" r="3" fill="#fff"></circle><path d="M52 71 Q60 77 68 71" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"></path></svg></div>
            <div class="min-w-0">
              <p class="text-xs font-extrabold text-emerald-700 truncate">가치 살핌형</p>
              <p class="text-[11px] text-slate-600 truncate">#착한소비</p>
            </div>
          </button>
        
          <button data-type-id="need" class="intro-type-card type-pill flex items-center gap-3 rounded-2xl border border-sky-200 bg-sky-50 p-3 text-left">
            <div class="h-11 w-11 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#e0f2fe"></circle><rect x="34" y="34" width="52" height="54" rx="12" fill="#0ea5e9"></rect><rect x="44" y="28" width="32" height="10" rx="5" fill="#0284c7"></rect><circle cx="50" cy="58" r="3" fill="#fff"></circle><circle cx="70" cy="58" r="3" fill="#fff"></circle><path d="M52 69 Q60 74 68 69" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"></path></svg></div>
            <div class="min-w-0">
              <p class="text-xs font-extrabold text-sky-700 truncate">필요 먼저형</p>
              <p class="text-[11px] text-slate-600 truncate">#가성비최고</p>
            </div>
          </button>
        </div>
      </div>
    </section>

    <!-- VIEW 2: QUIZ (15 Questions) -->
    <section id="view-quiz" class="hidden fade-in space-y-5">
      <div class="glass-card rounded-3xl p-5 sm:p-7">
        <!-- Progress Header -->
        <div class="mb-5 space-y-2.5">
          <div class="flex flex-wrap items-center justify-between gap-2">
            <span id="quiz-progress-label" class="text-xs font-bold text-teal-700 sm:text-sm">문항 1 / 15</span>
            <div class="flex items-center gap-2">
              <button id="toggle-view-mode-btn" class="rounded-lg border border-slate-200 bg-slate-50 px-2.5 py-1 text-xs font-semibold text-slate-600 transition hover:bg-slate-100">
                전체 문항 한눈에 보기
              </button>
              <span id="quiz-answered-badge" class="rounded-full bg-teal-50 px-2.5 py-1 text-xs font-bold text-teal-700">0 / 15 완료</span>
            </div>
          </div>
          <div class="h-2.5 w-full overflow-hidden rounded-full bg-slate-100">
            <div id="quiz-progress-bar" class="h-full rounded-full bg-gradient-to-r from-teal-500 to-emerald-400 transition-all duration-300" style="width: 6.66%"></div>
          </div>
        </div>

        <!-- Single Question Mode -->
        <div id="single-question-container" class="space-y-6">
          <div class="rounded-2xl border border-teal-100 bg-gradient-to-br from-teal-50/60 to-white p-5 sm:p-7">
            <span id="single-q-num" class="inline-block rounded-lg bg-teal-600 px-2.5 py-1 text-xs font-bold text-white mb-3">Q1</span>
            <h3 id="single-q-text" class="text-lg font-bold leading-snug text-slate-900 sm:text-xl"></h3>
          </div>

          <div id="single-q-options" class="grid grid-cols-1 gap-3 sm:grid-cols-4"></div>

          <div class="flex items-center justify-between pt-2">
            <button id="prev-q-btn" class="inline-flex items-center gap-1.5 rounded-xl border border-slate-200 bg-white px-4 py-2.5 text-sm font-semibold text-slate-600 transition hover:bg-slate-50 disabled:opacity-40">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="chevron-left" class="lucide lucide-chevron-left h-4 w-4"><path d="m15 18-6-6 6-6"></path></svg>
              이전
            </button>
            <div class="flex items-center gap-2">
              <button id="next-q-btn" class="inline-flex items-center gap-1.5 rounded-xl bg-slate-800 px-5 py-2.5 text-sm font-bold text-white transition hover:bg-slate-900">
                다음
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="chevron-right" class="lucide lucide-chevron-right h-4 w-4"><path d="m9 18 6-6-6-6"></path></svg>
              </button>
              <button id="submit-quiz-btn" class="hidden inline-flex items-center gap-2 rounded-xl bg-teal-600 px-6 py-2.5 text-sm font-bold text-white shadow-md shadow-teal-600/20 transition hover:bg-teal-700">
                결과 확인하기
                <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="check-circle-2" class="lucide lucide-check-circle-2 h-4 w-4"><circle cx="12" cy="12" r="10"></circle><path d="m9 12 2 2 4-4"></path></svg>
              </button>
            </div>
          </div>
        </div>

        <!-- All Questions Table/List Mode (Inspired by attached textbook table) -->
        <div id="all-questions-container" class="hidden space-y-4">
          <div class="rounded-xl bg-teal-700 px-4 py-2.5 text-xs font-bold text-white flex justify-between items-center">
            <span>나의 소비 트렌드 (15문항)</span>
            <span>별 1(전혀) ~ 별 4(항상)</span>
          </div>
          <div id="all-questions-list" class="divide-y divide-slate-200 rounded-2xl border border-slate-200 bg-white"></div>
          <div class="flex justify-end pt-3">
            <button id="submit-all-btn" class="inline-flex items-center gap-2 rounded-xl bg-teal-600 px-6 py-3 text-sm font-bold text-white shadow-md shadow-teal-600/20 transition hover:bg-teal-700">
              나는 어떤 소비자일까? 결과 보기
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="sparkles" class="lucide lucide-sparkles h-4 w-4"><path d="M9.937 15.5A2 2 0 0 0 8.5 14.063l-6.135-1.582a.5.5 0 0 1 0-.962L8.5 9.936A2 2 0 0 0 9.937 8.5l1.582-6.135a.5.5 0 0 1 .963 0L14.063 8.5A2 2 0 0 0 15.5 9.937l6.135 1.581a.5.5 0 0 1 0 .964L15.5 14.063a2 2 0 0 0-1.437 1.437l-1.582 6.135a.5.5 0 0 1-.963 0z"></path><path d="M20 3v4"></path><path d="M22 5h-4"></path><path d="M4 17v2"></path><path d="M5 18H3"></path></svg>
            </button>
          </div>
        </div>

        <p id="quiz-error-msg" class="hidden mt-3 rounded-xl bg-rose-50 px-4 py-2.5 text-xs font-semibold text-rose-600 border border-rose-200"></p>
      </div>
    </section>

    <!-- VIEW 3: INDIVIDUAL RESULT (MBTI Style) -->
    <section id="view-result" class="hidden fade-in space-y-6">
      <div id="result-hero-card" class="glass-card overflow-hidden rounded-3xl p-6 sm:p-8">
        <div class="flex flex-col items-center gap-6 md:flex-row">
          <div id="result-avatar-box" class="flex h-40 w-40 shrink-0 items-center justify-center rounded-3xl p-4 shadow-inner sm:h-48 sm:w-48"></div>

          <div class="flex-1 space-y-3 text-center md:text-left">
            <div class="flex flex-wrap items-center justify-center gap-2 md:justify-start">
              <span id="result-student-badge" class="rounded-full bg-slate-100 px-3 py-1 text-xs font-bold text-slate-700"></span>
              <span id="result-mbti-code" class="rounded-full px-3 py-1 text-xs font-extrabold tracking-wider"></span>
            </div>

            <p class="text-sm font-semibold text-slate-500">
              나는 <span class="border-b-2 border-dashed border-teal-400 px-2 font-extrabold text-teal-700" id="result-blank-fill"></span> 소비자이다!
            </p>

            <h2 id="result-type-title" class="text-2xl font-extrabold text-slate-900 sm:text-3xl"></h2>
            <p id="result-tagline" class="text-sm font-bold sm:text-base"></p>
            <div id="result-hashtags" class="flex flex-wrap justify-center gap-1.5 md:justify-start"></div>
          </div>
        </div>

        <div class="mt-6 grid gap-4 md:grid-cols-3">
          <div class="rounded-2xl bg-slate-50 p-4 border border-slate-200/70 md:col-span-2">
            <h4 class="mb-1.5 flex items-center gap-1.5 text-sm font-bold text-slate-800">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="smile" class="lucide lucide-smile h-4 w-4 text-teal-600"><circle cx="12" cy="12" r="10"></circle><path d="M8 14s1.5 2 4 2 4-2 4-2"></path><line x1="9" x2="9.01" y1="9" y2="9"></line><line x1="15" x2="15.01" y1="9" y2="9"></line></svg>
              나의 소비 스타일 설명
            </h4>
            <p id="result-description" class="text-sm leading-relaxed text-slate-700"></p>
          </div>
          <div class="rounded-2xl bg-emerald-50/70 p-4 border border-emerald-200/70">
            <h4 class="mb-1.5 flex items-center gap-1.5 text-sm font-bold text-emerald-800">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="thumbs-up" class="lucide lucide-thumbs-up h-4 w-4 text-emerald-600"><path d="M7 10v12"></path><path d="M15 5.88 14 10h5.83a2 2 0 0 1 1.92 2.56l-2.33 8A2 2 0 0 1 17.5 22H4a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2h2.76a2 2 0 0 0 1.79-1.11L12 2a3.13 3.13 0 0 1 3 3.88Z"></path></svg>
              나의 멋진 강점
            </h4>
            <p id="result-strength" class="text-sm leading-relaxed text-emerald-900"></p>
          </div>
        </div>

        <div class="mt-4 rounded-2xl bg-amber-50/80 p-4 border border-amber-200/70">
          <h4 class="mb-1 flex items-center gap-1.5 text-sm font-bold text-amber-900">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="lightbulb" class="lucide lucide-lightbulb h-4 w-4 text-amber-600"><path d="M15 14c.2-1 .7-1.7 1.5-2.5 1-.9 1.5-2.2 1.5-3.5A6 6 0 0 0 6 8c0 1 .2 2.2 1.5 3.5.7.7 1.3 1.5 1.5 2.5"></path><path d="M9 18h6"></path><path d="M10 22h4"></path></svg>
            더 똑똑한 소비자가 되기 위한 한 걸음 팁
          </h4>
          <p id="result-tip" class="text-sm leading-relaxed text-amber-950"></p>
        </div>
      </div>

      <!-- My 6-Type Score Breakdown -->
      <div class="glass-card rounded-3xl p-6">
        <div class="mb-4 flex flex-wrap items-center justify-between gap-2">
          <div>
            <h3 class="text-base font-bold text-slate-900">나의 6가지 소비 성향 분석 그래프</h3>
            <p class="text-xs text-slate-500">막대를 클릭하면 다른 유형의 자세한 설명도 바로 볼 수 있어요.</p>
          </div>
          <span id="result-secondary-badge" class="rounded-full bg-indigo-50 px-3 py-1 text-xs font-bold text-indigo-700 border border-indigo-200"></span>
        </div>
        <div class="relative h-64 w-full">
          <canvas id="my-scores-chart"></canvas>
        </div>
      </div>

      <!-- Action Footer: Go to Class Ranking + Copy Result Code -->
      <div class="glass-card rounded-3xl p-5 sm:p-6 flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
        <div class="space-y-1">
          <h4 class="text-sm font-bold text-slate-800">참여가 완료되었어요!</h4>
          <p class="text-xs text-slate-600">우리 반 친구들은 어떤 유형이 가장 많은지 순위를 확인하고, 다른 유형 정보도 살펴보세요.</p>
        </div>
        <div class="flex flex-wrap gap-2">
          <button id="copy-share-code-btn" class="inline-flex items-center gap-1.5 rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-xs font-bold text-slate-700 transition hover:bg-slate-50 sm:text-sm">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="copy" class="lucide lucide-copy h-4 w-4"><rect width="14" height="14" x="8" y="8" rx="2" ry="2"></rect><path d="M4 16c-1.1 0-2-.9-2-2V4c0-1.1.9-2 2-2h10c1.1 0 2 .9 2 2"></path></svg>
            선생님께 제출할 결과 코드 복사
          </button>
          <button id="goto-class-btn" class="inline-flex items-center gap-1.5 rounded-xl bg-teal-600 px-5 py-2.5 text-xs font-bold text-white shadow-md shadow-teal-600/20 transition hover:bg-teal-700 sm:text-sm">
            우리 학급의 소비 유형 보기
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="bar-chart-3" class="lucide lucide-bar-chart-3 h-4 w-4"><path d="M3 3v16a2 2 0 0 0 2 2h16"></path><path d="M18 17V9"></path><path d="M13 17V5"></path><path d="M8 17v-3"></path></svg>
          </button>
          <button id="retake-btn" class="inline-flex items-center gap-1.5 rounded-xl border border-teal-200 bg-teal-50 px-4 py-2.5 text-xs font-bold text-teal-700 transition hover:bg-teal-100 sm:text-sm">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="rotate-ccw" class="lucide lucide-rotate-ccw h-4 w-4"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"></path><path d="M3 3v5h5"></path></svg>
            다시 검사하기
          </button>
        </div>
      </div>
    </section>

    <!-- VIEW 4: CLASS DASHBOARD ("우리 학급의 소비 유형") -->
    <section id="view-class" class="fade-in space-y-6 hidden">
      <div class="glass-card rounded-3xl p-6 sm:p-8">
        <div class="flex flex-col gap-4 sm:flex-row sm:items-center sm:justify-between">
          <div>
            <div class="inline-flex items-center gap-1.5 rounded-full bg-indigo-50 px-3 py-1 text-xs font-bold text-indigo-700 border border-indigo-200 mb-2">
              <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="users" class="lucide lucide-users h-3.5 w-3.5"><path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"></path><circle cx="9" cy="7" r="4"></circle><path d="M22 21v-2a4 4 0 0 0-3-3.87"></path><path d="M16 3.13a4 4 0 0 1 0 7.75"></path></svg>
              학급 전체 통계 및 순위
            </div>
            <h2 class="text-2xl font-extrabold text-slate-900">우리 학급의 소비 유형</h2>
            <p class="text-sm text-slate-600 mt-1">
              가장 많은 소비 유형부터 차례대로 순위를 보여줍니다. <strong class="text-teal-700">각 유형 카드를 누르면 내가 해당하지 않는 다른 유형의 설명도 자세히 볼 수 있어요!</strong>
            </p>
          </div>
          <div class="rounded-2xl bg-teal-50 px-4 py-3 text-center border border-teal-200 shrink-0">
            <p class="text-xs font-semibold text-teal-700">총 참여 학생</p>
            <p id="class-total-count" class="text-2xl font-extrabold text-teal-900">28명</p>
          </div>
        </div>

        <!-- Sample / Live Data Status Banner -->
        <div id="class-data-banner" class="mt-4 flex flex-wrap items-center justify-between gap-2 rounded-2xl border border-slate-200 bg-slate-50 px-4 py-3 text-xs text-slate-600">
          <span id="class-data-status-text">현재 <strong>예시 학급 데이터(28명)</strong>를 미리 보고 있어요. 실제 학생이 체크리스트를 완료하면 우리 반 데이터로 자동 전환됩니다.</span>
          <div class="flex flex-wrap gap-2">
            <button id="open-import-modal-btn" class="rounded-lg bg-white border border-slate-300 px-3 py-1.5 font-semibold text-slate-700 hover:bg-slate-100">
              + 학생 결과 코드 합산
            </button>
            <button id="load-sample-btn" class="rounded-lg bg-indigo-50 border border-indigo-200 px-3 py-1.5 font-semibold text-indigo-700 hover:bg-indigo-100">
              예시 학급(28명) 불러오기
            </button>
            <button id="reset-class-btn" class="rounded-lg bg-rose-50 border border-rose-200 px-3 py-1.5 font-semibold text-rose-700 hover:bg-rose-100">
              기록 초기화
            </button>
          </div>
        </div>

        <!-- Class Ranking Chart -->
        <div class="mt-6 rounded-2xl border border-slate-200 bg-white p-4">
          <div class="relative h-64 w-full">
            <canvas id="class-ranking-chart" width="956" height="320" style="display: block; box-sizing: border-box; height: 256px; width: 764px;"></canvas>
          </div>
        </div>

        <!-- Ranked Cards (1st to 6th) -->
        <div class="mt-6">
          <div class="mb-3 flex items-center justify-between">
            <h3 class="text-base font-bold text-slate-800">1위 ~ 6위 소비 유형 순위 (유형별 정보 확인하기)</h3>
            <span class="text-xs text-slate-500">카드를 클릭하면 상세 설명이 열립니다</span>
          </div>
          <div id="class-ranking-list" class="grid grid-cols-1 gap-3 sm:grid-cols-2">
          <button data-type-id="together" data-rank="🥇 1위" class="rank-card type-pill flex items-center justify-between gap-3 rounded-2xl border border-blue-200 bg-white p-4 text-left">
            <div class="flex items-center gap-3 min-w-0">
              <div class="h-14 w-14 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#dbeafe"></circle><circle cx="45" cy="54" r="18" fill="#3b82f6"></circle><circle cx="77" cy="58" r="16" fill="#60a5fa"></circle><circle cx="40" cy="51" r="2.5" fill="#fff"></circle><circle cx="50" cy="51" r="2.5" fill="#fff"></circle><path d="M40 59 Q45 64 50 59" stroke="#fff" stroke-width="2.5" fill="none" stroke-linecap="round"></path><circle cx="73" cy="55" r="2.3" fill="#fff"></circle><circle cx="81" cy="55" r="2.3" fill="#fff"></circle><path d="M72 63 Q77 67 82 63" stroke="#fff" stroke-width="2.3" fill="none" stroke-linecap="round"></path><path d="M55 30 L58 24 L61 30 L67 33 L61 36 L58 42 L55 36 L49 33 Z" fill="#f59e0b"></path></svg></div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs font-extrabold text-slate-800">🥇 1위</span>
                  
                </div>
                <h4 class="mt-1 text-base font-extrabold text-slate-900 truncate">함께 발견형</h4>
                <p class="text-xs text-slate-500 truncate">친구들과 좋은 것을 함께 나누고 발견하는 트렌드 레이더!</p>
              </div>
            </div>
            <div class="text-right shrink-0">
              <p class="text-lg font-extrabold text-blue-700">7명</p>
              <p class="text-xs font-semibold text-slate-500">25%</p>
              <span class="mt-1 inline-block text-[11px] font-bold text-teal-600">설명 보기 →</span>
            </div>
          </button>
        
          <button data-type-id="need" data-rank="🥈 2위" class="rank-card type-pill flex items-center justify-between gap-3 rounded-2xl border border-sky-200 bg-white p-4 text-left">
            <div class="flex items-center gap-3 min-w-0">
              <div class="h-14 w-14 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#e0f2fe"></circle><rect x="34" y="34" width="52" height="54" rx="12" fill="#0ea5e9"></rect><rect x="44" y="28" width="32" height="10" rx="5" fill="#0284c7"></rect><circle cx="50" cy="58" r="3" fill="#fff"></circle><circle cx="70" cy="58" r="3" fill="#fff"></circle><path d="M52 69 Q60 74 68 69" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"></path></svg></div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs font-extrabold text-slate-800">🥈 2위</span>
                  
                </div>
                <h4 class="mt-1 text-base font-extrabold text-slate-900 truncate">필요 먼저형</h4>
                <p class="text-xs text-slate-500 truncate">꼭 필요한지 먼저 따져보는 합리적인 용돈 마스터!</p>
              </div>
            </div>
            <div class="text-right shrink-0">
              <p class="text-lg font-extrabold text-sky-700">6명</p>
              <p class="text-xs font-semibold text-slate-500">21%</p>
              <span class="mt-1 inline-block text-[11px] font-bold text-teal-600">설명 보기 →</span>
            </div>
          </button>
        
          <button data-type-id="impulse" data-rank="🥉 3위" class="rank-card type-pill flex items-center justify-between gap-3 rounded-2xl border border-pink-200 bg-white p-4 text-left">
            <div class="flex items-center gap-3 min-w-0">
              <div class="h-14 w-14 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#fce7f3"></circle><path d="M60 28 L68 48 L90 50 L73 64 L78 86 L60 74 L42 86 L47 64 L30 50 L52 48 Z" fill="#ec4899"></path><circle cx="53" cy="57" r="2.8" fill="#fff"></circle><circle cx="67" cy="57" r="2.8" fill="#fff"></circle><path d="M55 66 Q60 70 65 66" stroke="#fff" stroke-width="2.5" fill="none" stroke-linecap="round"></path></svg></div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs font-extrabold text-slate-800">🥉 3위</span>
                  
                </div>
                <h4 class="mt-1 text-base font-extrabold text-slate-900 truncate">설렘 선택형</h4>
                <p class="text-xs text-slate-500 truncate">마음이 끌리는 순간을 놓치지 않는 반짝 직감러!</p>
              </div>
            </div>
            <div class="text-right shrink-0">
              <p class="text-lg font-extrabold text-pink-700">5명</p>
              <p class="text-xs font-semibold text-slate-500">18%</p>
              <span class="mt-1 inline-block text-[11px] font-bold text-teal-600">설명 보기 →</span>
            </div>
          </button>
        
          <button data-type-id="express" data-rank="4위" class="rank-card type-pill flex items-center justify-between gap-3 rounded-2xl border border-violet-200 bg-white p-4 text-left">
            <div class="flex items-center gap-3 min-w-0">
              <div class="h-14 w-14 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#ede9fe"></circle><rect x="34" y="34" width="52" height="52" rx="18" fill="#8b5cf6"></rect><path d="M40 46 L50 38 L60 46 L70 38 L80 46" stroke="#fde047" stroke-width="3.5" fill="none" stroke-linecap="round" stroke-linejoin="round"></path><circle cx="50" cy="62" r="3" fill="#fff"></circle><circle cx="70" cy="62" r="3" fill="#fff"></circle><path d="M53 72 Q60 77 67 72" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"></path></svg></div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs font-extrabold text-slate-800">4위</span>
                  
                </div>
                <h4 class="mt-1 text-base font-extrabold text-slate-900 truncate">나다움 표현형</h4>
                <p class="text-xs text-slate-500 truncate">나만의 색깔과 멋을 당당하게 보여주는 스타일리스트!</p>
              </div>
            </div>
            <div class="text-right shrink-0">
              <p class="text-lg font-extrabold text-violet-700">4명</p>
              <p class="text-xs font-semibold text-slate-500">14%</p>
              <span class="mt-1 inline-block text-[11px] font-bold text-teal-600">설명 보기 →</span>
            </div>
          </button>
        
          <button data-type-id="value" data-rank="5위" class="rank-card type-pill flex items-center justify-between gap-3 rounded-2xl border border-emerald-200 bg-white p-4 text-left">
            <div class="flex items-center gap-3 min-w-0">
              <div class="h-14 w-14 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#d1fae5"></circle><circle cx="60" cy="62" r="30" fill="#10b981"></circle><path d="M60 32 C60 22, 76 20, 78 30 C70 36, 62 35, 60 32 Z" fill="#059669"></path><circle cx="50" cy="60" r="3" fill="#fff"></circle><circle cx="70" cy="60" r="3" fill="#fff"></circle><path d="M52 71 Q60 77 68 71" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"></path></svg></div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs font-extrabold text-slate-800">5위</span>
                  
                </div>
                <h4 class="mt-1 text-base font-extrabold text-slate-900 truncate">가치 살핌형</h4>
                <p class="text-xs text-slate-500 truncate">나와 지구, 우리 모두를 함께 생각하는 따뜻한 소비자!</p>
              </div>
            </div>
            <div class="text-right shrink-0">
              <p class="text-lg font-extrabold text-emerald-700">4명</p>
              <p class="text-xs font-semibold text-slate-500">14%</p>
              <span class="mt-1 inline-block text-[11px] font-bold text-teal-600">설명 보기 →</span>
            </div>
          </button>
        
          <button data-type-id="abundant" data-rank="6위" class="rank-card type-pill flex items-center justify-between gap-3 rounded-2xl border border-amber-200 bg-white p-4 text-left">
            <div class="flex items-center gap-3 min-w-0">
              <div class="h-14 w-14 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#fef3c7"></circle><rect x="30" y="42" width="60" height="48" rx="14" fill="#f59e0b"></rect><path d="M42 42 C42 28, 78 28, 78 42" stroke="#d97706" stroke-width="5" fill="none"></path><circle cx="49" cy="62" r="3" fill="#fff"></circle><circle cx="71" cy="62" r="3" fill="#fff"></circle><path d="M52 72 Q60 79 68 72" stroke="#fff" stroke-width="3" fill="none" stroke-linecap="round"></path><circle cx="88" cy="34" r="8" fill="#fbbf24"></circle></svg></div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs font-extrabold text-slate-800">6위</span>
                  
                </div>
                <h4 class="mt-1 text-base font-extrabold text-slate-900 truncate">넉넉한 만족형</h4>
                <p class="text-xs text-slate-500 truncate">지금 이 순간의 즐거움을 넉넉하게 누리는 해피 바이러스!</p>
              </div>
            </div>
            <div class="text-right shrink-0">
              <p class="text-lg font-extrabold text-amber-700">2명</p>
              <p class="text-xs font-semibold text-slate-500">7%</p>
              <span class="mt-1 inline-block text-[11px] font-bold text-teal-600">설명 보기 →</span>
            </div>
          </button>
        </div>
        </div>
      </div>
    </section>
  </main>

  <!-- MODAL 1: Type Detail Modal (for viewing any of the 6 types) -->
  <div id="type-detail-modal" class="fixed inset-0 z-50 items-center justify-center bg-slate-900/50 p-4 backdrop-blur-sm hidden">
    <div class="glass-card relative max-h-[90vh] w-full max-w-lg overflow-y-auto rounded-3xl bg-white p-6 shadow-2xl">
      <button id="close-type-modal-btn" class="absolute right-4 top-4 rounded-full p-2 text-slate-400 hover:bg-slate-100 hover:text-slate-700">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="x" class="lucide lucide-x h-5 w-5"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
      </button>
      <div id="type-modal-body" class="space-y-4">
        <div class="flex items-center gap-4">
          <div class="h-20 w-20 shrink-0"><svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#d1fae5"></circle><circle cx="60" cy="62" r="30" fill="#10b981"></circle><path d="M60 32 C60 22, 76 20, 78 30 C70 36, 62 35, 60 32 Z" fill="#059669"></path><circle cx="50" cy="60" r="3" fill="#fff"></circle><circle cx="70" cy="60" r="3" fill="#fff"></circle><path d="M52 71 Q60 77 68 71" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"></path></svg></div>
          <div>
            <div class="flex flex-wrap items-center gap-1.5 mb-1">
              <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold bg-emerald-100 text-emerald-800">VAL-세상지킴</span>
              
              <span class="rounded-full bg-slate-100 px-2.5 py-0.5 text-[11px] font-bold text-slate-700">5위</span>
            </div>
            <h3 class="text-xl font-extrabold text-slate-900">가치 살핌형</h3>
            <p class="text-xs font-semibold text-emerald-700 mt-0.5">나와 지구, 우리 모두를 함께 생각하는 따뜻한 소비자!</p>
          </div>
        </div>
        <div class="flex flex-wrap gap-1.5">
          <span class="rounded-full bg-slate-100 px-2.5 py-1 text-xs font-semibold text-slate-600">#착한소비</span><span class="rounded-full bg-slate-100 px-2.5 py-1 text-xs font-semibold text-slate-600">#친환경체크</span><span class="rounded-full bg-slate-100 px-2.5 py-1 text-xs font-semibold text-slate-600">#신중한시선</span>
        </div>
        <div class="rounded-2xl bg-emerald-50 border border-emerald-200 p-4 space-y-2">
          <h4 class="text-xs font-extrabold text-emerald-700">어떤 소비 스타일인가요?</h4>
          <p class="text-sm leading-relaxed text-slate-700">물건의 가격이나 유행뿐만 아니라 인체에 안전한지, 지구 환경과 사회에 좋은 영향을 주는지 꼼꼼히 살피는 타입이에요. 소비를 통해 더 나은 세상을 만드는 데 관심이 많아요.</p>
        </div>
        <div class="rounded-2xl bg-emerald-50 border border-emerald-200 p-4 space-y-1">
          <h4 class="text-xs font-extrabold text-emerald-800">이 유형의 멋진 강점</h4>
          <p class="text-sm leading-relaxed text-emerald-900">시야가 넓고 배려심이 깊으며, 성숙하고 책임감 있는 판단으로 주변 친구들에게도 좋은 본보기가 돼요!</p>
        </div>
        <div class="rounded-2xl bg-amber-50 border border-amber-200 p-4 space-y-1">
          <h4 class="text-xs font-extrabold text-amber-800">더 똑똑한 소비를 위한 팁</h4>
          <p class="text-sm leading-relaxed text-amber-950">모든 조건을 완벽하게 맞추려다 보면 고르는 게 피곤할 수 있어요. "오늘은 환경 마크 하나만 확인하자"처럼 가벼운 기준도 좋아요.</p>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL 2: QR Code Access Modal -->
  <div id="qr-modal" class="fixed inset-0 z-50 items-center justify-center bg-slate-900/50 p-4 backdrop-blur-sm flex">
    <div class="glass-card relative max-h-[92vh] w-full max-w-md overflow-y-auto rounded-3xl bg-white p-6 shadow-2xl">
      <button id="close-qr-modal-btn" class="absolute right-4 top-4 rounded-full p-2 text-slate-400 hover:bg-slate-100 hover:text-slate-700">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="x" class="lucide lucide-x h-5 w-5"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
      </button>
      <div class="space-y-4 text-center">
        <div class="mx-auto flex h-11 w-11 items-center justify-center rounded-2xl bg-teal-100 text-teal-700">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="qr-code" class="lucide lucide-qr-code h-6 w-6"><rect width="5" height="5" x="3" y="3" rx="1"></rect><rect width="5" height="5" x="16" y="3" rx="1"></rect><rect width="5" height="5" x="3" y="16" rx="1"></rect><path d="M21 16h-3a2 2 0 0 0-2 2v3"></path><path d="M21 21v.01"></path><path d="M12 7v3a2 2 0 0 1-2 2H7"></path><path d="M3 12h.01"></path><path d="M12 3h.01"></path><path d="M12 16v.01"></path><path d="M16 12h1"></path><path d="M21 12v.01"></path><path d="M12 21v-1"></path></svg>
        </div>
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">QR코드로 바로 접속하기</h3>
          <p class="mt-1 text-xs leading-relaxed text-slate-600">
            스마트폰 카메라로 아래 QR코드를 스캔하면 <strong>「나의 소비 유형은 무엇일까?」</strong> 체크리스트에 바로 접속할 수 있어요.
          </p>
        </div>

        <div id="qr-preview-warning" class="rounded-xl border border-amber-200 bg-amber-50 p-3 text-left text-[11px] leading-relaxed text-amber-900">
          <strong>안내:</strong> 현재 미리보기 주소는 내 컴퓨터 안에서만 열리므로, 스마트폰으로 스캔해도 창이 뜨지 않습니다. 아래 <strong>HTML 파일 저장</strong> 후 무료 웹 호스팅(예: Netlify Drop, GitHub Pages)이나 학교 사이트에 올린 주소를 입력해 주세요!
        </div>

        <div class="flex flex-col items-center justify-center rounded-2xl border-2 border-dashed border-teal-200 bg-teal-50/40 p-5">
          <div id="qr-code-display" class="rounded-xl bg-white p-3 shadow-sm"><svg version="1.1" xmlns="http://www.w3.org/2000/svg" width="249px" height="249px" viewBox="0 0 249 249" preserveAspectRatio="xMinYMin meet" class="h-44 w-44"><rect width="100%" height="100%" fill="white" cx="0" cy="0"></rect><path d="M2,2l5,0 0,5 -5,0 0,-5z M7,2l5,0 0,5 -5,0 0,-5z M12,2l5,0 0,5 -5,0 0,-5z M17,2l5,0 0,5 -5,0 0,-5z M22,2l5,0 0,5 -5,0 0,-5z M27,2l5,0 0,5 -5,0 0,-5z M32,2l5,0 0,5 -5,0 0,-5z M42,2l5,0 0,5 -5,0 0,-5z M47,2l5,0 0,5 -5,0 0,-5z M72,2l5,0 0,5 -5,0 0,-5z M82,2l5,0 0,5 -5,0 0,-5z M92,2l5,0 0,5 -5,0 0,-5z M107,2l5,0 0,5 -5,0 0,-5z M112,2l5,0 0,5 -5,0 0,-5z M122,2l5,0 0,5 -5,0 0,-5z M137,2l5,0 0,5 -5,0 0,-5z M152,2l5,0 0,5 -5,0 0,-5z M167,2l5,0 0,5 -5,0 0,-5z M172,2l5,0 0,5 -5,0 0,-5z M182,2l5,0 0,5 -5,0 0,-5z M187,2l5,0 0,5 -5,0 0,-5z M202,2l5,0 0,5 -5,0 0,-5z M212,2l5,0 0,5 -5,0 0,-5z M217,2l5,0 0,5 -5,0 0,-5z M222,2l5,0 0,5 -5,0 0,-5z M227,2l5,0 0,5 -5,0 0,-5z M232,2l5,0 0,5 -5,0 0,-5z M237,2l5,0 0,5 -5,0 0,-5z M242,2l5,0 0,5 -5,0 0,-5z M2,7l5,0 0,5 -5,0 0,-5z M32,7l5,0 0,5 -5,0 0,-5z M42,7l5,0 0,5 -5,0 0,-5z M52,7l5,0 0,5 -5,0 0,-5z M82,7l5,0 0,5 -5,0 0,-5z M87,7l5,0 0,5 -5,0 0,-5z M97,7l5,0 0,5 -5,0 0,-5z M107,7l5,0 0,5 -5,0 0,-5z M112,7l5,0 0,5 -5,0 0,-5z M127,7l5,0 0,5 -5,0 0,-5z M132,7l5,0 0,5 -5,0 0,-5z M137,7l5,0 0,5 -5,0 0,-5z M142,7l5,0 0,5 -5,0 0,-5z M162,7l5,0 0,5 -5,0 0,-5z M167,7l5,0 0,5 -5,0 0,-5z M172,7l5,0 0,5 -5,0 0,-5z M182,7l5,0 0,5 -5,0 0,-5z M187,7l5,0 0,5 -5,0 0,-5z M192,7l5,0 0,5 -5,0 0,-5z M197,7l5,0 0,5 -5,0 0,-5z M202,7l5,0 0,5 -5,0 0,-5z M212,7l5,0 0,5 -5,0 0,-5z M242,7l5,0 0,5 -5,0 0,-5z M2,12l5,0 0,5 -5,0 0,-5z M12,12l5,0 0,5 -5,0 0,-5z M17,12l5,0 0,5 -5,0 0,-5z M22,12l5,0 0,5 -5,0 0,-5z M32,12l5,0 0,5 -5,0 0,-5z M42,12l5,0 0,5 -5,0 0,-5z M47,12l5,0 0,5 -5,0 0,-5z M52,12l5,0 0,5 -5,0 0,-5z M67,12l5,0 0,5 -5,0 0,-5z M82,12l5,0 0,5 -5,0 0,-5z M92,12l5,0 0,5 -5,0 0,-5z M102,12l5,0 0,5 -5,0 0,-5z M112,12l5,0 0,5 -5,0 0,-5z M122,12l5,0 0,5 -5,0 0,-5z M137,12l5,0 0,5 -5,0 0,-5z M152,12l5,0 0,5 -5,0 0,-5z M157,12l5,0 0,5 -5,0 0,-5z M162,12l5,0 0,5 -5,0 0,-5z M172,12l5,0 0,5 -5,0 0,-5z M177,12l5,0 0,5 -5,0 0,-5z M187,12l5,0 0,5 -5,0 0,-5z M197,12l5,0 0,5 -5,0 0,-5z M202,12l5,0 0,5 -5,0 0,-5z M212,12l5,0 0,5 -5,0 0,-5z M222,12l5,0 0,5 -5,0 0,-5z M227,12l5,0 0,5 -5,0 0,-5z M232,12l5,0 0,5 -5,0 0,-5z M242,12l5,0 0,5 -5,0 0,-5z M2,17l5,0 0,5 -5,0 0,-5z M12,17l5,0 0,5 -5,0 0,-5z M17,17l5,0 0,5 -5,0 0,-5z M22,17l5,0 0,5 -5,0 0,-5z M32,17l5,0 0,5 -5,0 0,-5z M47,17l5,0 0,5 -5,0 0,-5z M52,17l5,0 0,5 -5,0 0,-5z M57,17l5,0 0,5 -5,0 0,-5z M67,17l5,0 0,5 -5,0 0,-5z M72,17l5,0 0,5 -5,0 0,-5z M82,17l5,0 0,5 -5,0 0,-5z M87,17l5,0 0,5 -5,0 0,-5z M102,17l5,0 0,5 -5,0 0,-5z M107,17l5,0 0,5 -5,0 0,-5z M112,17l5,0 0,5 -5,0 0,-5z M117,17l5,0 0,5 -5,0 0,-5z M132,17l5,0 0,5 -5,0 0,-5z M137,17l5,0 0,5 -5,0 0,-5z M142,17l5,0 0,5 -5,0 0,-5z M152,17l5,0 0,5 -5,0 0,-5z M157,17l5,0 0,5 -5,0 0,-5z M162,17l5,0 0,5 -5,0 0,-5z M172,17l5,0 0,5 -5,0 0,-5z M177,17l5,0 0,5 -5,0 0,-5z M182,17l5,0 0,5 -5,0 0,-5z M187,17l5,0 0,5 -5,0 0,-5z M197,17l5,0 0,5 -5,0 0,-5z M212,17l5,0 0,5 -5,0 0,-5z M222,17l5,0 0,5 -5,0 0,-5z M227,17l5,0 0,5 -5,0 0,-5z M232,17l5,0 0,5 -5,0 0,-5z M242,17l5,0 0,5 -5,0 0,-5z M2,22l5,0 0,5 -5,0 0,-5z M12,22l5,0 0,5 -5,0 0,-5z M17,22l5,0 0,5 -5,0 0,-5z M22,22l5,0 0,5 -5,0 0,-5z M32,22l5,0 0,5 -5,0 0,-5z M42,22l5,0 0,5 -5,0 0,-5z M47,22l5,0 0,5 -5,0 0,-5z M57,22l5,0 0,5 -5,0 0,-5z M62,22l5,0 0,5 -5,0 0,-5z M97,22l5,0 0,5 -5,0 0,-5z M107,22l5,0 0,5 -5,0 0,-5z M112,22l5,0 0,5 -5,0 0,-5z M117,22l5,0 0,5 -5,0 0,-5z M122,22l5,0 0,5 -5,0 0,-5z M127,22l5,0 0,5 -5,0 0,-5z M132,22l5,0 0,5 -5,0 0,-5z M142,22l5,0 0,5 -5,0 0,-5z M152,22l5,0 0,5 -5,0 0,-5z M157,22l5,0 0,5 -5,0 0,-5z M162,22l5,0 0,5 -5,0 0,-5z M182,22l5,0 0,5 -5,0 0,-5z M187,22l5,0 0,5 -5,0 0,-5z M212,22l5,0 0,5 -5,0 0,-5z M222,22l5,0 0,5 -5,0 0,-5z M227,22l5,0 0,5 -5,0 0,-5z M232,22l5,0 0,5 -5,0 0,-5z M242,22l5,0 0,5 -5,0 0,-5z M2,27l5,0 0,5 -5,0 0,-5z M32,27l5,0 0,5 -5,0 0,-5z M52,27l5,0 0,5 -5,0 0,-5z M67,27l5,0 0,5 -5,0 0,-5z M82,27l5,0 0,5 -5,0 0,-5z M87,27l5,0 0,5 -5,0 0,-5z M92,27l5,0 0,5 -5,0 0,-5z M102,27l5,0 0,5 -5,0 0,-5z M107,27l5,0 0,5 -5,0 0,-5z M112,27l5,0 0,5 -5,0 0,-5z M132,27l5,0 0,5 -5,0 0,-5z M137,27l5,0 0,5 -5,0 0,-5z M157,27l5,0 0,5 -5,0 0,-5z M167,27l5,0 0,5 -5,0 0,-5z M182,27l5,0 0,5 -5,0 0,-5z M192,27l5,0 0,5 -5,0 0,-5z M212,27l5,0 0,5 -5,0 0,-5z M242,27l5,0 0,5 -5,0 0,-5z M2,32l5,0 0,5 -5,0 0,-5z M7,32l5,0 0,5 -5,0 0,-5z M12,32l5,0 0,5 -5,0 0,-5z M17,32l5,0 0,5 -5,0 0,-5z M22,32l5,0 0,5 -5,0 0,-5z M27,32l5,0 0,5 -5,0 0,-5z M32,32l5,0 0,5 -5,0 0,-5z M42,32l5,0 0,5 -5,0 0,-5z M52,32l5,0 0,5 -5,0 0,-5z M62,32l5,0 0,5 -5,0 0,-5z M72,32l5,0 0,5 -5,0 0,-5z M82,32l5,0 0,5 -5,0 0,-5z M92,32l5,0 0,5 -5,0 0,-5z M102,32l5,0 0,5 -5,0 0,-5z M112,32l5,0 0,5 -5,0 0,-5z M122,32l5,0 0,5 -5,0 0,-5z M132,32l5,0 0,5 -5,0 0,-5z M142,32l5,0 0,5 -5,0 0,-5z M152,32l5,0 0,5 -5,0 0,-5z M162,32l5,0 0,5 -5,0 0,-5z M172,32l5,0 0,5 -5,0 0,-5z M182,32l5,0 0,5 -5,0 0,-5z M192,32l5,0 0,5 -5,0 0,-5z M202,32l5,0 0,5 -5,0 0,-5z M212,32l5,0 0,5 -5,0 0,-5z M217,32l5,0 0,5 -5,0 0,-5z M222,32l5,0 0,5 -5,0 0,-5z M227,32l5,0 0,5 -5,0 0,-5z M232,32l5,0 0,5 -5,0 0,-5z M237,32l5,0 0,5 -5,0 0,-5z M242,32l5,0 0,5 -5,0 0,-5z M57,37l5,0 0,5 -5,0 0,-5z M77,37l5,0 0,5 -5,0 0,-5z M87,37l5,0 0,5 -5,0 0,-5z M107,37l5,0 0,5 -5,0 0,-5z M112,37l5,0 0,5 -5,0 0,-5z M132,37l5,0 0,5 -5,0 0,-5z M142,37l5,0 0,5 -5,0 0,-5z M147,37l5,0 0,5 -5,0 0,-5z M152,37l5,0 0,5 -5,0 0,-5z M157,37l5,0 0,5 -5,0 0,-5z M192,37l5,0 0,5 -5,0 0,-5z M197,37l5,0 0,5 -5,0 0,-5z M202,37l5,0 0,5 -5,0 0,-5z M2,42l5,0 0,5 -5,0 0,-5z M17,42l5,0 0,5 -5,0 0,-5z M22,42l5,0 0,5 -5,0 0,-5z M27,42l5,0 0,5 -5,0 0,-5z M32,42l5,0 0,5 -5,0 0,-5z M37,42l5,0 0,5 -5,0 0,-5z M42,42l5,0 0,5 -5,0 0,-5z M47,42l5,0 0,5 -5,0 0,-5z M57,42l5,0 0,5 -5,0 0,-5z M62,42l5,0 0,5 -5,0 0,-5z M67,42l5,0 0,5 -5,0 0,-5z M92,42l5,0 0,5 -5,0 0,-5z M97,42l5,0 0,5 -5,0 0,-5z M102,42l5,0 0,5 -5,0 0,-5z M107,42l5,0 0,5 -5,0 0,-5z M112,42l5,0 0,5 -5,0 0,-5z M117,42l5,0 0,5 -5,0 0,-5z M122,42l5,0 0,5 -5,0 0,-5z M127,42l5,0 0,5 -5,0 0,-5z M132,42l5,0 0,5 -5,0 0,-5z M142,42l5,0 0,5 -5,0 0,-5z M147,42l5,0 0,5 -5,0 0,-5z M152,42l5,0 0,5 -5,0 0,-5z M167,42l5,0 0,5 -5,0 0,-5z M177,42l5,0 0,5 -5,0 0,-5z M182,42l5,0 0,5 -5,0 0,-5z M192,42l5,0 0,5 -5,0 0,-5z M207,42l5,0 0,5 -5,0 0,-5z M222,42l5,0 0,5 -5,0 0,-5z M232,42l5,0 0,5 -5,0 0,-5z M237,42l5,0 0,5 -5,0 0,-5z M242,42l5,0 0,5 -5,0 0,-5z M7,47l5,0 0,5 -5,0 0,-5z M12,47l5,0 0,5 -5,0 0,-5z M17,47l5,0 0,5 -5,0 0,-5z M37,47l5,0 0,5 -5,0 0,-5z M42,47l5,0 0,5 -5,0 0,-5z M62,47l5,0 0,5 -5,0 0,-5z M72,47l5,0 0,5 -5,0 0,-5z M77,47l5,0 0,5 -5,0 0,-5z M87,47l5,0 0,5 -5,0 0,-5z M102,47l5,0 0,5 -5,0 0,-5z M112,47l5,0 0,5 -5,0 0,-5z M132,47l5,0 0,5 -5,0 0,-5z M147,47l5,0 0,5 -5,0 0,-5z M152,47l5,0 0,5 -5,0 0,-5z M167,47l5,0 0,5 -5,0 0,-5z M172,47l5,0 0,5 -5,0 0,-5z M177,47l5,0 0,5 -5,0 0,-5z M187,47l5,0 0,5 -5,0 0,-5z M192,47l5,0 0,5 -5,0 0,-5z M202,47l5,0 0,5 -5,0 0,-5z M212,47l5,0 0,5 -5,0 0,-5z M222,47l5,0 0,5 -5,0 0,-5z M232,47l5,0 0,5 -5,0 0,-5z M12,52l5,0 0,5 -5,0 0,-5z M17,52l5,0 0,5 -5,0 0,-5z M27,52l5,0 0,5 -5,0 0,-5z M32,52l5,0 0,5 -5,0 0,-5z M42,52l5,0 0,5 -5,0 0,-5z M47,52l5,0 0,5 -5,0 0,-5z M57,52l5,0 0,5 -5,0 0,-5z M67,52l5,0 0,5 -5,0 0,-5z M72,52l5,0 0,5 -5,0 0,-5z M82,52l5,0 0,5 -5,0 0,-5z M92,52l5,0 0,5 -5,0 0,-5z M107,52l5,0 0,5 -5,0 0,-5z M112,52l5,0 0,5 -5,0 0,-5z M127,52l5,0 0,5 -5,0 0,-5z M137,52l5,0 0,5 -5,0 0,-5z M147,52l5,0 0,5 -5,0 0,-5z M157,52l5,0 0,5 -5,0 0,-5z M162,52l5,0 0,5 -5,0 0,-5z M172,52l5,0 0,5 -5,0 0,-5z M182,52l5,0 0,5 -5,0 0,-5z M217,52l5,0 0,5 -5,0 0,-5z M222,52l5,0 0,5 -5,0 0,-5z M232,52l5,0 0,5 -5,0 0,-5z M242,52l5,0 0,5 -5,0 0,-5z M2,57l5,0 0,5 -5,0 0,-5z M37,57l5,0 0,5 -5,0 0,-5z M57,57l5,0 0,5 -5,0 0,-5z M62,57l5,0 0,5 -5,0 0,-5z M77,57l5,0 0,5 -5,0 0,-5z M82,57l5,0 0,5 -5,0 0,-5z M107,57l5,0 0,5 -5,0 0,-5z M112,57l5,0 0,5 -5,0 0,-5z M127,57l5,0 0,5 -5,0 0,-5z M132,57l5,0 0,5 -5,0 0,-5z M157,57l5,0 0,5 -5,0 0,-5z M162,57l5,0 0,5 -5,0 0,-5z M172,57l5,0 0,5 -5,0 0,-5z M197,57l5,0 0,5 -5,0 0,-5z M207,57l5,0 0,5 -5,0 0,-5z M217,57l5,0 0,5 -5,0 0,-5z M222,57l5,0 0,5 -5,0 0,-5z M232,57l5,0 0,5 -5,0 0,-5z M237,57l5,0 0,5 -5,0 0,-5z M242,57l5,0 0,5 -5,0 0,-5z M12,62l5,0 0,5 -5,0 0,-5z M32,62l5,0 0,5 -5,0 0,-5z M57,62l5,0 0,5 -5,0 0,-5z M82,62l5,0 0,5 -5,0 0,-5z M102,62l5,0 0,5 -5,0 0,-5z M107,62l5,0 0,5 -5,0 0,-5z M117,62l5,0 0,5 -5,0 0,-5z M122,62l5,0 0,5 -5,0 0,-5z M127,62l5,0 0,5 -5,0 0,-5z M132,62l5,0 0,5 -5,0 0,-5z M142,62l5,0 0,5 -5,0 0,-5z M147,62l5,0 0,5 -5,0 0,-5z M157,62l5,0 0,5 -5,0 0,-5z M162,62l5,0 0,5 -5,0 0,-5z M167,62l5,0 0,5 -5,0 0,-5z M182,62l5,0 0,5 -5,0 0,-5z M197,62l5,0 0,5 -5,0 0,-5z M207,62l5,0 0,5 -5,0 0,-5z M217,62l5,0 0,5 -5,0 0,-5z M222,62l5,0 0,5 -5,0 0,-5z M237,62l5,0 0,5 -5,0 0,-5z M2,67l5,0 0,5 -5,0 0,-5z M72,67l5,0 0,5 -5,0 0,-5z M77,67l5,0 0,5 -5,0 0,-5z M87,67l5,0 0,5 -5,0 0,-5z M97,67l5,0 0,5 -5,0 0,-5z M102,67l5,0 0,5 -5,0 0,-5z M132,67l5,0 0,5 -5,0 0,-5z M147,67l5,0 0,5 -5,0 0,-5z M152,67l5,0 0,5 -5,0 0,-5z M167,67l5,0 0,5 -5,0 0,-5z M182,67l5,0 0,5 -5,0 0,-5z M192,67l5,0 0,5 -5,0 0,-5z M197,67l5,0 0,5 -5,0 0,-5z M212,67l5,0 0,5 -5,0 0,-5z M217,67l5,0 0,5 -5,0 0,-5z M222,67l5,0 0,5 -5,0 0,-5z M227,67l5,0 0,5 -5,0 0,-5z M237,67l5,0 0,5 -5,0 0,-5z M2,72l5,0 0,5 -5,0 0,-5z M12,72l5,0 0,5 -5,0 0,-5z M27,72l5,0 0,5 -5,0 0,-5z M32,72l5,0 0,5 -5,0 0,-5z M42,72l5,0 0,5 -5,0 0,-5z M67,72l5,0 0,5 -5,0 0,-5z M72,72l5,0 0,5 -5,0 0,-5z M82,72l5,0 0,5 -5,0 0,-5z M92,72l5,0 0,5 -5,0 0,-5z M112,72l5,0 0,5 -5,0 0,-5z M122,72l5,0 0,5 -5,0 0,-5z M127,72l5,0 0,5 -5,0 0,-5z M132,72l5,0 0,5 -5,0 0,-5z M137,72l5,0 0,5 -5,0 0,-5z M142,72l5,0 0,5 -5,0 0,-5z M147,72l5,0 0,5 -5,0 0,-5z M162,72l5,0 0,5 -5,0 0,-5z M167,72l5,0 0,5 -5,0 0,-5z M177,72l5,0 0,5 -5,0 0,-5z M182,72l5,0 0,5 -5,0 0,-5z M187,72l5,0 0,5 -5,0 0,-5z M192,72l5,0 0,5 -5,0 0,-5z M217,72l5,0 0,5 -5,0 0,-5z M222,72l5,0 0,5 -5,0 0,-5z M227,72l5,0 0,5 -5,0 0,-5z M237,72l5,0 0,5 -5,0 0,-5z M242,72l5,0 0,5 -5,0 0,-5z M12,77l5,0 0,5 -5,0 0,-5z M22,77l5,0 0,5 -5,0 0,-5z M27,77l5,0 0,5 -5,0 0,-5z M42,77l5,0 0,5 -5,0 0,-5z M52,77l5,0 0,5 -5,0 0,-5z M62,77l5,0 0,5 -5,0 0,-5z M67,77l5,0 0,5 -5,0 0,-5z M77,77l5,0 0,5 -5,0 0,-5z M87,77l5,0 0,5 -5,0 0,-5z M102,77l5,0 0,5 -5,0 0,-5z M112,77l5,0 0,5 -5,0 0,-5z M127,77l5,0 0,5 -5,0 0,-5z M132,77l5,0 0,5 -5,0 0,-5z M142,77l5,0 0,5 -5,0 0,-5z M147,77l5,0 0,5 -5,0 0,-5z M152,77l5,0 0,5 -5,0 0,-5z M157,77l5,0 0,5 -5,0 0,-5z M172,77l5,0 0,5 -5,0 0,-5z M177,77l5,0 0,5 -5,0 0,-5z M202,77l5,0 0,5 -5,0 0,-5z M217,77l5,0 0,5 -5,0 0,-5z M232,77l5,0 0,5 -5,0 0,-5z M242,77l5,0 0,5 -5,0 0,-5z M2,82l5,0 0,5 -5,0 0,-5z M17,82l5,0 0,5 -5,0 0,-5z M22,82l5,0 0,5 -5,0 0,-5z M32,82l5,0 0,5 -5,0 0,-5z M42,82l5,0 0,5 -5,0 0,-5z M47,82l5,0 0,5 -5,0 0,-5z M62,82l5,0 0,5 -5,0 0,-5z M77,82l5,0 0,5 -5,0 0,-5z M87,82l5,0 0,5 -5,0 0,-5z M122,82l5,0 0,5 -5,0 0,-5z M127,82l5,0 0,5 -5,0 0,-5z M137,82l5,0 0,5 -5,0 0,-5z M147,82l5,0 0,5 -5,0 0,-5z M152,82l5,0 0,5 -5,0 0,-5z M162,82l5,0 0,5 -5,0 0,-5z M167,82l5,0 0,5 -5,0 0,-5z M172,82l5,0 0,5 -5,0 0,-5z M177,82l5,0 0,5 -5,0 0,-5z M182,82l5,0 0,5 -5,0 0,-5z M187,82l5,0 0,5 -5,0 0,-5z M192,82l5,0 0,5 -5,0 0,-5z M202,82l5,0 0,5 -5,0 0,-5z M207,82l5,0 0,5 -5,0 0,-5z M212,82l5,0 0,5 -5,0 0,-5z M222,82l5,0 0,5 -5,0 0,-5z M232,82l5,0 0,5 -5,0 0,-5z M237,82l5,0 0,5 -5,0 0,-5z M7,87l5,0 0,5 -5,0 0,-5z M22,87l5,0 0,5 -5,0 0,-5z M37,87l5,0 0,5 -5,0 0,-5z M42,87l5,0 0,5 -5,0 0,-5z M47,87l5,0 0,5 -5,0 0,-5z M57,87l5,0 0,5 -5,0 0,-5z M72,87l5,0 0,5 -5,0 0,-5z M77,87l5,0 0,5 -5,0 0,-5z M82,87l5,0 0,5 -5,0 0,-5z M87,87l5,0 0,5 -5,0 0,-5z M92,87l5,0 0,5 -5,0 0,-5z M97,87l5,0 0,5 -5,0 0,-5z M117,87l5,0 0,5 -5,0 0,-5z M152,87l5,0 0,5 -5,0 0,-5z M167,87l5,0 0,5 -5,0 0,-5z M172,87l5,0 0,5 -5,0 0,-5z M182,87l5,0 0,5 -5,0 0,-5z M197,87l5,0 0,5 -5,0 0,-5z M202,87l5,0 0,5 -5,0 0,-5z M207,87l5,0 0,5 -5,0 0,-5z M212,87l5,0 0,5 -5,0 0,-5z M222,87l5,0 0,5 -5,0 0,-5z M227,87l5,0 0,5 -5,0 0,-5z M232,87l5,0 0,5 -5,0 0,-5z M237,87l5,0 0,5 -5,0 0,-5z M2,92l5,0 0,5 -5,0 0,-5z M17,92l5,0 0,5 -5,0 0,-5z M32,92l5,0 0,5 -5,0 0,-5z M37,92l5,0 0,5 -5,0 0,-5z M42,92l5,0 0,5 -5,0 0,-5z M72,92l5,0 0,5 -5,0 0,-5z M82,92l5,0 0,5 -5,0 0,-5z M97,92l5,0 0,5 -5,0 0,-5z M112,92l5,0 0,5 -5,0 0,-5z M117,92l5,0 0,5 -5,0 0,-5z M127,92l5,0 0,5 -5,0 0,-5z M137,92l5,0 0,5 -5,0 0,-5z M142,92l5,0 0,5 -5,0 0,-5z M147,92l5,0 0,5 -5,0 0,-5z M157,92l5,0 0,5 -5,0 0,-5z M167,92l5,0 0,5 -5,0 0,-5z M202,92l5,0 0,5 -5,0 0,-5z M217,92l5,0 0,5 -5,0 0,-5z M227,92l5,0 0,5 -5,0 0,-5z M232,92l5,0 0,5 -5,0 0,-5z M242,92l5,0 0,5 -5,0 0,-5z M2,97l5,0 0,5 -5,0 0,-5z M7,97l5,0 0,5 -5,0 0,-5z M12,97l5,0 0,5 -5,0 0,-5z M17,97l5,0 0,5 -5,0 0,-5z M22,97l5,0 0,5 -5,0 0,-5z M37,97l5,0 0,5 -5,0 0,-5z M47,97l5,0 0,5 -5,0 0,-5z M67,97l5,0 0,5 -5,0 0,-5z M72,97l5,0 0,5 -5,0 0,-5z M92,97l5,0 0,5 -5,0 0,-5z M97,97l5,0 0,5 -5,0 0,-5z M102,97l5,0 0,5 -5,0 0,-5z M107,97l5,0 0,5 -5,0 0,-5z M117,97l5,0 0,5 -5,0 0,-5z M127,97l5,0 0,5 -5,0 0,-5z M132,97l5,0 0,5 -5,0 0,-5z M142,97l5,0 0,5 -5,0 0,-5z M152,97l5,0 0,5 -5,0 0,-5z M157,97l5,0 0,5 -5,0 0,-5z M197,97l5,0 0,5 -5,0 0,-5z M202,97l5,0 0,5 -5,0 0,-5z M207,97l5,0 0,5 -5,0 0,-5z M212,97l5,0 0,5 -5,0 0,-5z M227,97l5,0 0,5 -5,0 0,-5z M242,97l5,0 0,5 -5,0 0,-5z M2,102l5,0 0,5 -5,0 0,-5z M17,102l5,0 0,5 -5,0 0,-5z M27,102l5,0 0,5 -5,0 0,-5z M32,102l5,0 0,5 -5,0 0,-5z M42,102l5,0 0,5 -5,0 0,-5z M52,102l5,0 0,5 -5,0 0,-5z M57,102l5,0 0,5 -5,0 0,-5z M67,102l5,0 0,5 -5,0 0,-5z M72,102l5,0 0,5 -5,0 0,-5z M77,102l5,0 0,5 -5,0 0,-5z M87,102l5,0 0,5 -5,0 0,-5z M102,102l5,0 0,5 -5,0 0,-5z M107,102l5,0 0,5 -5,0 0,-5z M117,102l5,0 0,5 -5,0 0,-5z M122,102l5,0 0,5 -5,0 0,-5z M142,102l5,0 0,5 -5,0 0,-5z M147,102l5,0 0,5 -5,0 0,-5z M152,102l5,0 0,5 -5,0 0,-5z M167,102l5,0 0,5 -5,0 0,-5z M172,102l5,0 0,5 -5,0 0,-5z M177,102l5,0 0,5 -5,0 0,-5z M182,102l5,0 0,5 -5,0 0,-5z M192,102l5,0 0,5 -5,0 0,-5z M197,102l5,0 0,5 -5,0 0,-5z M217,102l5,0 0,5 -5,0 0,-5z M2,107l5,0 0,5 -5,0 0,-5z M7,107l5,0 0,5 -5,0 0,-5z M27,107l5,0 0,5 -5,0 0,-5z M52,107l5,0 0,5 -5,0 0,-5z M62,107l5,0 0,5 -5,0 0,-5z M77,107l5,0 0,5 -5,0 0,-5z M82,107l5,0 0,5 -5,0 0,-5z M102,107l5,0 0,5 -5,0 0,-5z M107,107l5,0 0,5 -5,0 0,-5z M117,107l5,0 0,5 -5,0 0,-5z M132,107l5,0 0,5 -5,0 0,-5z M137,107l5,0 0,5 -5,0 0,-5z M152,107l5,0 0,5 -5,0 0,-5z M162,107l5,0 0,5 -5,0 0,-5z M167,107l5,0 0,5 -5,0 0,-5z M172,107l5,0 0,5 -5,0 0,-5z M177,107l5,0 0,5 -5,0 0,-5z M187,107l5,0 0,5 -5,0 0,-5z M192,107l5,0 0,5 -5,0 0,-5z M197,107l5,0 0,5 -5,0 0,-5z M202,107l5,0 0,5 -5,0 0,-5z M212,107l5,0 0,5 -5,0 0,-5z M217,107l5,0 0,5 -5,0 0,-5z M227,107l5,0 0,5 -5,0 0,-5z M237,107l5,0 0,5 -5,0 0,-5z M2,112l5,0 0,5 -5,0 0,-5z M7,112l5,0 0,5 -5,0 0,-5z M12,112l5,0 0,5 -5,0 0,-5z M17,112l5,0 0,5 -5,0 0,-5z M22,112l5,0 0,5 -5,0 0,-5z M27,112l5,0 0,5 -5,0 0,-5z M32,112l5,0 0,5 -5,0 0,-5z M37,112l5,0 0,5 -5,0 0,-5z M42,112l5,0 0,5 -5,0 0,-5z M47,112l5,0 0,5 -5,0 0,-5z M52,112l5,0 0,5 -5,0 0,-5z M57,112l5,0 0,5 -5,0 0,-5z M72,112l5,0 0,5 -5,0 0,-5z M77,112l5,0 0,5 -5,0 0,-5z M82,112l5,0 0,5 -5,0 0,-5z M97,112l5,0 0,5 -5,0 0,-5z M102,112l5,0 0,5 -5,0 0,-5z M112,112l5,0 0,5 -5,0 0,-5z M117,112l5,0 0,5 -5,0 0,-5z M122,112l5,0 0,5 -5,0 0,-5z M127,112l5,0 0,5 -5,0 0,-5z M132,112l5,0 0,5 -5,0 0,-5z M142,112l5,0 0,5 -5,0 0,-5z M157,112l5,0 0,5 -5,0 0,-5z M162,112l5,0 0,5 -5,0 0,-5z M172,112l5,0 0,5 -5,0 0,-5z M177,112l5,0 0,5 -5,0 0,-5z M182,112l5,0 0,5 -5,0 0,-5z M197,112l5,0 0,5 -5,0 0,-5z M202,112l5,0 0,5 -5,0 0,-5z M207,112l5,0 0,5 -5,0 0,-5z M212,112l5,0 0,5 -5,0 0,-5z M217,112l5,0 0,5 -5,0 0,-5z M222,112l5,0 0,5 -5,0 0,-5z M227,112l5,0 0,5 -5,0 0,-5z M232,112l5,0 0,5 -5,0 0,-5z M237,112l5,0 0,5 -5,0 0,-5z M242,112l5,0 0,5 -5,0 0,-5z M22,117l5,0 0,5 -5,0 0,-5z M42,117l5,0 0,5 -5,0 0,-5z M57,117l5,0 0,5 -5,0 0,-5z M62,117l5,0 0,5 -5,0 0,-5z M67,117l5,0 0,5 -5,0 0,-5z M72,117l5,0 0,5 -5,0 0,-5z M82,117l5,0 0,5 -5,0 0,-5z M87,117l5,0 0,5 -5,0 0,-5z M107,117l5,0 0,5 -5,0 0,-5z M112,117l5,0 0,5 -5,0 0,-5z M132,117l5,0 0,5 -5,0 0,-5z M137,117l5,0 0,5 -5,0 0,-5z M147,117l5,0 0,5 -5,0 0,-5z M157,117l5,0 0,5 -5,0 0,-5z M162,117l5,0 0,5 -5,0 0,-5z M177,117l5,0 0,5 -5,0 0,-5z M192,117l5,0 0,5 -5,0 0,-5z M197,117l5,0 0,5 -5,0 0,-5z M202,117l5,0 0,5 -5,0 0,-5z M222,117l5,0 0,5 -5,0 0,-5z M232,117l5,0 0,5 -5,0 0,-5z M2,122l5,0 0,5 -5,0 0,-5z M17,122l5,0 0,5 -5,0 0,-5z M22,122l5,0 0,5 -5,0 0,-5z M32,122l5,0 0,5 -5,0 0,-5z M42,122l5,0 0,5 -5,0 0,-5z M47,122l5,0 0,5 -5,0 0,-5z M52,122l5,0 0,5 -5,0 0,-5z M77,122l5,0 0,5 -5,0 0,-5z M82,122l5,0 0,5 -5,0 0,-5z M92,122l5,0 0,5 -5,0 0,-5z M97,122l5,0 0,5 -5,0 0,-5z M107,122l5,0 0,5 -5,0 0,-5z M112,122l5,0 0,5 -5,0 0,-5z M122,122l5,0 0,5 -5,0 0,-5z M132,122l5,0 0,5 -5,0 0,-5z M142,122l5,0 0,5 -5,0 0,-5z M147,122l5,0 0,5 -5,0 0,-5z M152,122l5,0 0,5 -5,0 0,-5z M162,122l5,0 0,5 -5,0 0,-5z M172,122l5,0 0,5 -5,0 0,-5z M182,122l5,0 0,5 -5,0 0,-5z M192,122l5,0 0,5 -5,0 0,-5z M197,122l5,0 0,5 -5,0 0,-5z M202,122l5,0 0,5 -5,0 0,-5z M212,122l5,0 0,5 -5,0 0,-5z M222,122l5,0 0,5 -5,0 0,-5z M237,122l5,0 0,5 -5,0 0,-5z M242,122l5,0 0,5 -5,0 0,-5z M17,127l5,0 0,5 -5,0 0,-5z M22,127l5,0 0,5 -5,0 0,-5z M42,127l5,0 0,5 -5,0 0,-5z M52,127l5,0 0,5 -5,0 0,-5z M57,127l5,0 0,5 -5,0 0,-5z M62,127l5,0 0,5 -5,0 0,-5z M72,127l5,0 0,5 -5,0 0,-5z M82,127l5,0 0,5 -5,0 0,-5z M87,127l5,0 0,5 -5,0 0,-5z M92,127l5,0 0,5 -5,0 0,-5z M102,127l5,0 0,5 -5,0 0,-5z M112,127l5,0 0,5 -5,0 0,-5z M132,127l5,0 0,5 -5,0 0,-5z M142,127l5,0 0,5 -5,0 0,-5z M147,127l5,0 0,5 -5,0 0,-5z M152,127l5,0 0,5 -5,0 0,-5z M157,127l5,0 0,5 -5,0 0,-5z M177,127l5,0 0,5 -5,0 0,-5z M182,127l5,0 0,5 -5,0 0,-5z M192,127l5,0 0,5 -5,0 0,-5z M202,127l5,0 0,5 -5,0 0,-5z M222,127l5,0 0,5 -5,0 0,-5z M227,127l5,0 0,5 -5,0 0,-5z M237,127l5,0 0,5 -5,0 0,-5z M2,132l5,0 0,5 -5,0 0,-5z M22,132l5,0 0,5 -5,0 0,-5z M27,132l5,0 0,5 -5,0 0,-5z M32,132l5,0 0,5 -5,0 0,-5z M37,132l5,0 0,5 -5,0 0,-5z M42,132l5,0 0,5 -5,0 0,-5z M67,132l5,0 0,5 -5,0 0,-5z M77,132l5,0 0,5 -5,0 0,-5z M87,132l5,0 0,5 -5,0 0,-5z M92,132l5,0 0,5 -5,0 0,-5z M97,132l5,0 0,5 -5,0 0,-5z M102,132l5,0 0,5 -5,0 0,-5z M112,132l5,0 0,5 -5,0 0,-5z M117,132l5,0 0,5 -5,0 0,-5z M122,132l5,0 0,5 -5,0 0,-5z M127,132l5,0 0,5 -5,0 0,-5z M132,132l5,0 0,5 -5,0 0,-5z M137,132l5,0 0,5 -5,0 0,-5z M157,132l5,0 0,5 -5,0 0,-5z M162,132l5,0 0,5 -5,0 0,-5z M177,132l5,0 0,5 -5,0 0,-5z M192,132l5,0 0,5 -5,0 0,-5z M197,132l5,0 0,5 -5,0 0,-5z M202,132l5,0 0,5 -5,0 0,-5z M207,132l5,0 0,5 -5,0 0,-5z M212,132l5,0 0,5 -5,0 0,-5z M217,132l5,0 0,5 -5,0 0,-5z M222,132l5,0 0,5 -5,0 0,-5z M227,132l5,0 0,5 -5,0 0,-5z M237,132l5,0 0,5 -5,0 0,-5z M242,132l5,0 0,5 -5,0 0,-5z M7,137l5,0 0,5 -5,0 0,-5z M17,137l5,0 0,5 -5,0 0,-5z M22,137l5,0 0,5 -5,0 0,-5z M42,137l5,0 0,5 -5,0 0,-5z M47,137l5,0 0,5 -5,0 0,-5z M62,137l5,0 0,5 -5,0 0,-5z M67,137l5,0 0,5 -5,0 0,-5z M87,137l5,0 0,5 -5,0 0,-5z M102,137l5,0 0,5 -5,0 0,-5z M112,137l5,0 0,5 -5,0 0,-5z M127,137l5,0 0,5 -5,0 0,-5z M132,137l5,0 0,5 -5,0 0,-5z M137,137l5,0 0,5 -5,0 0,-5z M147,137l5,0 0,5 -5,0 0,-5z M152,137l5,0 0,5 -5,0 0,-5z M172,137l5,0 0,5 -5,0 0,-5z M177,137l5,0 0,5 -5,0 0,-5z M187,137l5,0 0,5 -5,0 0,-5z M192,137l5,0 0,5 -5,0 0,-5z M197,137l5,0 0,5 -5,0 0,-5z M202,137l5,0 0,5 -5,0 0,-5z M207,137l5,0 0,5 -5,0 0,-5z M222,137l5,0 0,5 -5,0 0,-5z M232,137l5,0 0,5 -5,0 0,-5z M237,137l5,0 0,5 -5,0 0,-5z M2,142l5,0 0,5 -5,0 0,-5z M12,142l5,0 0,5 -5,0 0,-5z M22,142l5,0 0,5 -5,0 0,-5z M32,142l5,0 0,5 -5,0 0,-5z M42,142l5,0 0,5 -5,0 0,-5z M47,142l5,0 0,5 -5,0 0,-5z M62,142l5,0 0,5 -5,0 0,-5z M102,142l5,0 0,5 -5,0 0,-5z M112,142l5,0 0,5 -5,0 0,-5z M122,142l5,0 0,5 -5,0 0,-5z M132,142l5,0 0,5 -5,0 0,-5z M147,142l5,0 0,5 -5,0 0,-5z M152,142l5,0 0,5 -5,0 0,-5z M162,142l5,0 0,5 -5,0 0,-5z M172,142l5,0 0,5 -5,0 0,-5z M182,142l5,0 0,5 -5,0 0,-5z M197,142l5,0 0,5 -5,0 0,-5z M207,142l5,0 0,5 -5,0 0,-5z M217,142l5,0 0,5 -5,0 0,-5z M232,142l5,0 0,5 -5,0 0,-5z M242,142l5,0 0,5 -5,0 0,-5z M7,147l5,0 0,5 -5,0 0,-5z M62,147l5,0 0,5 -5,0 0,-5z M67,147l5,0 0,5 -5,0 0,-5z M77,147l5,0 0,5 -5,0 0,-5z M82,147l5,0 0,5 -5,0 0,-5z M87,147l5,0 0,5 -5,0 0,-5z M97,147l5,0 0,5 -5,0 0,-5z M102,147l5,0 0,5 -5,0 0,-5z M112,147l5,0 0,5 -5,0 0,-5z M117,147l5,0 0,5 -5,0 0,-5z M122,147l5,0 0,5 -5,0 0,-5z M137,147l5,0 0,5 -5,0 0,-5z M147,147l5,0 0,5 -5,0 0,-5z M152,147l5,0 0,5 -5,0 0,-5z M157,147l5,0 0,5 -5,0 0,-5z M162,147l5,0 0,5 -5,0 0,-5z M167,147l5,0 0,5 -5,0 0,-5z M172,147l5,0 0,5 -5,0 0,-5z M177,147l5,0 0,5 -5,0 0,-5z M182,147l5,0 0,5 -5,0 0,-5z M202,147l5,0 0,5 -5,0 0,-5z M207,147l5,0 0,5 -5,0 0,-5z M212,147l5,0 0,5 -5,0 0,-5z M232,147l5,0 0,5 -5,0 0,-5z M237,147l5,0 0,5 -5,0 0,-5z M7,152l5,0 0,5 -5,0 0,-5z M22,152l5,0 0,5 -5,0 0,-5z M32,152l5,0 0,5 -5,0 0,-5z M37,152l5,0 0,5 -5,0 0,-5z M42,152l5,0 0,5 -5,0 0,-5z M47,152l5,0 0,5 -5,0 0,-5z M72,152l5,0 0,5 -5,0 0,-5z M82,152l5,0 0,5 -5,0 0,-5z M92,152l5,0 0,5 -5,0 0,-5z M97,152l5,0 0,5 -5,0 0,-5z M112,152l5,0 0,5 -5,0 0,-5z M122,152l5,0 0,5 -5,0 0,-5z M132,152l5,0 0,5 -5,0 0,-5z M142,152l5,0 0,5 -5,0 0,-5z M147,152l5,0 0,5 -5,0 0,-5z M167,152l5,0 0,5 -5,0 0,-5z M177,152l5,0 0,5 -5,0 0,-5z M187,152l5,0 0,5 -5,0 0,-5z M212,152l5,0 0,5 -5,0 0,-5z M222,152l5,0 0,5 -5,0 0,-5z M227,152l5,0 0,5 -5,0 0,-5z M242,152l5,0 0,5 -5,0 0,-5z M12,157l5,0 0,5 -5,0 0,-5z M27,157l5,0 0,5 -5,0 0,-5z M37,157l5,0 0,5 -5,0 0,-5z M42,157l5,0 0,5 -5,0 0,-5z M47,157l5,0 0,5 -5,0 0,-5z M57,157l5,0 0,5 -5,0 0,-5z M67,157l5,0 0,5 -5,0 0,-5z M72,157l5,0 0,5 -5,0 0,-5z M87,157l5,0 0,5 -5,0 0,-5z M92,157l5,0 0,5 -5,0 0,-5z M107,157l5,0 0,5 -5,0 0,-5z M112,157l5,0 0,5 -5,0 0,-5z M122,157l5,0 0,5 -5,0 0,-5z M127,157l5,0 0,5 -5,0 0,-5z M142,157l5,0 0,5 -5,0 0,-5z M152,157l5,0 0,5 -5,0 0,-5z M187,157l5,0 0,5 -5,0 0,-5z M192,157l5,0 0,5 -5,0 0,-5z M197,157l5,0 0,5 -5,0 0,-5z M202,157l5,0 0,5 -5,0 0,-5z M237,157l5,0 0,5 -5,0 0,-5z M242,157l5,0 0,5 -5,0 0,-5z M12,162l5,0 0,5 -5,0 0,-5z M17,162l5,0 0,5 -5,0 0,-5z M22,162l5,0 0,5 -5,0 0,-5z M32,162l5,0 0,5 -5,0 0,-5z M42,162l5,0 0,5 -5,0 0,-5z M47,162l5,0 0,5 -5,0 0,-5z M57,162l5,0 0,5 -5,0 0,-5z M67,162l5,0 0,5 -5,0 0,-5z M72,162l5,0 0,5 -5,0 0,-5z M77,162l5,0 0,5 -5,0 0,-5z M92,162l5,0 0,5 -5,0 0,-5z M102,162l5,0 0,5 -5,0 0,-5z M117,162l5,0 0,5 -5,0 0,-5z M132,162l5,0 0,5 -5,0 0,-5z M142,162l5,0 0,5 -5,0 0,-5z M147,162l5,0 0,5 -5,0 0,-5z M157,162l5,0 0,5 -5,0 0,-5z M167,162l5,0 0,5 -5,0 0,-5z M182,162l5,0 0,5 -5,0 0,-5z M197,162l5,0 0,5 -5,0 0,-5z M202,162l5,0 0,5 -5,0 0,-5z M207,162l5,0 0,5 -5,0 0,-5z M222,162l5,0 0,5 -5,0 0,-5z M237,162l5,0 0,5 -5,0 0,-5z M12,167l5,0 0,5 -5,0 0,-5z M17,167l5,0 0,5 -5,0 0,-5z M42,167l5,0 0,5 -5,0 0,-5z M47,167l5,0 0,5 -5,0 0,-5z M72,167l5,0 0,5 -5,0 0,-5z M82,167l5,0 0,5 -5,0 0,-5z M87,167l5,0 0,5 -5,0 0,-5z M92,167l5,0 0,5 -5,0 0,-5z M102,167l5,0 0,5 -5,0 0,-5z M107,167l5,0 0,5 -5,0 0,-5z M112,167l5,0 0,5 -5,0 0,-5z M122,167l5,0 0,5 -5,0 0,-5z M127,167l5,0 0,5 -5,0 0,-5z M142,167l5,0 0,5 -5,0 0,-5z M147,167l5,0 0,5 -5,0 0,-5z M152,167l5,0 0,5 -5,0 0,-5z M167,167l5,0 0,5 -5,0 0,-5z M172,167l5,0 0,5 -5,0 0,-5z M192,167l5,0 0,5 -5,0 0,-5z M197,167l5,0 0,5 -5,0 0,-5z M207,167l5,0 0,5 -5,0 0,-5z M222,167l5,0 0,5 -5,0 0,-5z M227,167l5,0 0,5 -5,0 0,-5z M232,167l5,0 0,5 -5,0 0,-5z M237,167l5,0 0,5 -5,0 0,-5z M2,172l5,0 0,5 -5,0 0,-5z M7,172l5,0 0,5 -5,0 0,-5z M17,172l5,0 0,5 -5,0 0,-5z M22,172l5,0 0,5 -5,0 0,-5z M27,172l5,0 0,5 -5,0 0,-5z M32,172l5,0 0,5 -5,0 0,-5z M37,172l5,0 0,5 -5,0 0,-5z M47,172l5,0 0,5 -5,0 0,-5z M67,172l5,0 0,5 -5,0 0,-5z M72,172l5,0 0,5 -5,0 0,-5z M77,172l5,0 0,5 -5,0 0,-5z M87,172l5,0 0,5 -5,0 0,-5z M107,172l5,0 0,5 -5,0 0,-5z M112,172l5,0 0,5 -5,0 0,-5z M122,172l5,0 0,5 -5,0 0,-5z M127,172l5,0 0,5 -5,0 0,-5z M132,172l5,0 0,5 -5,0 0,-5z M137,172l5,0 0,5 -5,0 0,-5z M147,172l5,0 0,5 -5,0 0,-5z M162,172l5,0 0,5 -5,0 0,-5z M167,172l5,0 0,5 -5,0 0,-5z M172,172l5,0 0,5 -5,0 0,-5z M182,172l5,0 0,5 -5,0 0,-5z M187,172l5,0 0,5 -5,0 0,-5z M207,172l5,0 0,5 -5,0 0,-5z M212,172l5,0 0,5 -5,0 0,-5z M217,172l5,0 0,5 -5,0 0,-5z M222,172l5,0 0,5 -5,0 0,-5z M227,172l5,0 0,5 -5,0 0,-5z M237,172l5,0 0,5 -5,0 0,-5z M242,172l5,0 0,5 -5,0 0,-5z M2,177l5,0 0,5 -5,0 0,-5z M12,177l5,0 0,5 -5,0 0,-5z M17,177l5,0 0,5 -5,0 0,-5z M37,177l5,0 0,5 -5,0 0,-5z M42,177l5,0 0,5 -5,0 0,-5z M47,177l5,0 0,5 -5,0 0,-5z M52,177l5,0 0,5 -5,0 0,-5z M62,177l5,0 0,5 -5,0 0,-5z M67,177l5,0 0,5 -5,0 0,-5z M82,177l5,0 0,5 -5,0 0,-5z M87,177l5,0 0,5 -5,0 0,-5z M97,177l5,0 0,5 -5,0 0,-5z M112,177l5,0 0,5 -5,0 0,-5z M122,177l5,0 0,5 -5,0 0,-5z M127,177l5,0 0,5 -5,0 0,-5z M132,177l5,0 0,5 -5,0 0,-5z M147,177l5,0 0,5 -5,0 0,-5z M152,177l5,0 0,5 -5,0 0,-5z M157,177l5,0 0,5 -5,0 0,-5z M162,177l5,0 0,5 -5,0 0,-5z M172,177l5,0 0,5 -5,0 0,-5z M197,177l5,0 0,5 -5,0 0,-5z M207,177l5,0 0,5 -5,0 0,-5z M227,177l5,0 0,5 -5,0 0,-5z M232,177l5,0 0,5 -5,0 0,-5z M242,177l5,0 0,5 -5,0 0,-5z M22,182l5,0 0,5 -5,0 0,-5z M32,182l5,0 0,5 -5,0 0,-5z M37,182l5,0 0,5 -5,0 0,-5z M47,182l5,0 0,5 -5,0 0,-5z M67,182l5,0 0,5 -5,0 0,-5z M77,182l5,0 0,5 -5,0 0,-5z M82,182l5,0 0,5 -5,0 0,-5z M87,182l5,0 0,5 -5,0 0,-5z M92,182l5,0 0,5 -5,0 0,-5z M107,182l5,0 0,5 -5,0 0,-5z M112,182l5,0 0,5 -5,0 0,-5z M142,182l5,0 0,5 -5,0 0,-5z M162,182l5,0 0,5 -5,0 0,-5z M182,182l5,0 0,5 -5,0 0,-5z M187,182l5,0 0,5 -5,0 0,-5z M197,182l5,0 0,5 -5,0 0,-5z M202,182l5,0 0,5 -5,0 0,-5z M207,182l5,0 0,5 -5,0 0,-5z M212,182l5,0 0,5 -5,0 0,-5z M17,187l5,0 0,5 -5,0 0,-5z M52,187l5,0 0,5 -5,0 0,-5z M57,187l5,0 0,5 -5,0 0,-5z M62,187l5,0 0,5 -5,0 0,-5z M87,187l5,0 0,5 -5,0 0,-5z M92,187l5,0 0,5 -5,0 0,-5z M97,187l5,0 0,5 -5,0 0,-5z M102,187l5,0 0,5 -5,0 0,-5z M112,187l5,0 0,5 -5,0 0,-5z M117,187l5,0 0,5 -5,0 0,-5z M122,187l5,0 0,5 -5,0 0,-5z M137,187l5,0 0,5 -5,0 0,-5z M142,187l5,0 0,5 -5,0 0,-5z M147,187l5,0 0,5 -5,0 0,-5z M152,187l5,0 0,5 -5,0 0,-5z M157,187l5,0 0,5 -5,0 0,-5z M177,187l5,0 0,5 -5,0 0,-5z M182,187l5,0 0,5 -5,0 0,-5z M187,187l5,0 0,5 -5,0 0,-5z M192,187l5,0 0,5 -5,0 0,-5z M197,187l5,0 0,5 -5,0 0,-5z M202,187l5,0 0,5 -5,0 0,-5z M207,187l5,0 0,5 -5,0 0,-5z M222,187l5,0 0,5 -5,0 0,-5z M232,187l5,0 0,5 -5,0 0,-5z M237,187l5,0 0,5 -5,0 0,-5z M7,192l5,0 0,5 -5,0 0,-5z M27,192l5,0 0,5 -5,0 0,-5z M32,192l5,0 0,5 -5,0 0,-5z M42,192l5,0 0,5 -5,0 0,-5z M47,192l5,0 0,5 -5,0 0,-5z M52,192l5,0 0,5 -5,0 0,-5z M57,192l5,0 0,5 -5,0 0,-5z M62,192l5,0 0,5 -5,0 0,-5z M67,192l5,0 0,5 -5,0 0,-5z M72,192l5,0 0,5 -5,0 0,-5z M82,192l5,0 0,5 -5,0 0,-5z M87,192l5,0 0,5 -5,0 0,-5z M97,192l5,0 0,5 -5,0 0,-5z M117,192l5,0 0,5 -5,0 0,-5z M122,192l5,0 0,5 -5,0 0,-5z M142,192l5,0 0,5 -5,0 0,-5z M147,192l5,0 0,5 -5,0 0,-5z M162,192l5,0 0,5 -5,0 0,-5z M177,192l5,0 0,5 -5,0 0,-5z M182,192l5,0 0,5 -5,0 0,-5z M192,192l5,0 0,5 -5,0 0,-5z M197,192l5,0 0,5 -5,0 0,-5z M202,192l5,0 0,5 -5,0 0,-5z M207,192l5,0 0,5 -5,0 0,-5z M212,192l5,0 0,5 -5,0 0,-5z M227,192l5,0 0,5 -5,0 0,-5z M232,192l5,0 0,5 -5,0 0,-5z M242,192l5,0 0,5 -5,0 0,-5z M7,197l5,0 0,5 -5,0 0,-5z M12,197l5,0 0,5 -5,0 0,-5z M17,197l5,0 0,5 -5,0 0,-5z M52,197l5,0 0,5 -5,0 0,-5z M57,197l5,0 0,5 -5,0 0,-5z M92,197l5,0 0,5 -5,0 0,-5z M107,197l5,0 0,5 -5,0 0,-5z M112,197l5,0 0,5 -5,0 0,-5z M147,197l5,0 0,5 -5,0 0,-5z M157,197l5,0 0,5 -5,0 0,-5z M167,197l5,0 0,5 -5,0 0,-5z M172,197l5,0 0,5 -5,0 0,-5z M197,197l5,0 0,5 -5,0 0,-5z M207,197l5,0 0,5 -5,0 0,-5z M217,197l5,0 0,5 -5,0 0,-5z M227,197l5,0 0,5 -5,0 0,-5z M232,197l5,0 0,5 -5,0 0,-5z M242,197l5,0 0,5 -5,0 0,-5z M2,202l5,0 0,5 -5,0 0,-5z M7,202l5,0 0,5 -5,0 0,-5z M12,202l5,0 0,5 -5,0 0,-5z M32,202l5,0 0,5 -5,0 0,-5z M37,202l5,0 0,5 -5,0 0,-5z M57,202l5,0 0,5 -5,0 0,-5z M62,202l5,0 0,5 -5,0 0,-5z M67,202l5,0 0,5 -5,0 0,-5z M77,202l5,0 0,5 -5,0 0,-5z M87,202l5,0 0,5 -5,0 0,-5z M92,202l5,0 0,5 -5,0 0,-5z M97,202l5,0 0,5 -5,0 0,-5z M112,202l5,0 0,5 -5,0 0,-5z M117,202l5,0 0,5 -5,0 0,-5z M122,202l5,0 0,5 -5,0 0,-5z M127,202l5,0 0,5 -5,0 0,-5z M132,202l5,0 0,5 -5,0 0,-5z M147,202l5,0 0,5 -5,0 0,-5z M157,202l5,0 0,5 -5,0 0,-5z M162,202l5,0 0,5 -5,0 0,-5z M182,202l5,0 0,5 -5,0 0,-5z M187,202l5,0 0,5 -5,0 0,-5z M192,202l5,0 0,5 -5,0 0,-5z M197,202l5,0 0,5 -5,0 0,-5z M202,202l5,0 0,5 -5,0 0,-5z M207,202l5,0 0,5 -5,0 0,-5z M212,202l5,0 0,5 -5,0 0,-5z M217,202l5,0 0,5 -5,0 0,-5z M222,202l5,0 0,5 -5,0 0,-5z M227,202l5,0 0,5 -5,0 0,-5z M232,202l5,0 0,5 -5,0 0,-5z M237,202l5,0 0,5 -5,0 0,-5z M242,202l5,0 0,5 -5,0 0,-5z M42,207l5,0 0,5 -5,0 0,-5z M52,207l5,0 0,5 -5,0 0,-5z M57,207l5,0 0,5 -5,0 0,-5z M62,207l5,0 0,5 -5,0 0,-5z M72,207l5,0 0,5 -5,0 0,-5z M77,207l5,0 0,5 -5,0 0,-5z M87,207l5,0 0,5 -5,0 0,-5z M97,207l5,0 0,5 -5,0 0,-5z M112,207l5,0 0,5 -5,0 0,-5z M132,207l5,0 0,5 -5,0 0,-5z M137,207l5,0 0,5 -5,0 0,-5z M152,207l5,0 0,5 -5,0 0,-5z M162,207l5,0 0,5 -5,0 0,-5z M167,207l5,0 0,5 -5,0 0,-5z M172,207l5,0 0,5 -5,0 0,-5z M182,207l5,0 0,5 -5,0 0,-5z M187,207l5,0 0,5 -5,0 0,-5z M197,207l5,0 0,5 -5,0 0,-5z M202,207l5,0 0,5 -5,0 0,-5z M222,207l5,0 0,5 -5,0 0,-5z M232,207l5,0 0,5 -5,0 0,-5z M237,207l5,0 0,5 -5,0 0,-5z M2,212l5,0 0,5 -5,0 0,-5z M7,212l5,0 0,5 -5,0 0,-5z M12,212l5,0 0,5 -5,0 0,-5z M17,212l5,0 0,5 -5,0 0,-5z M22,212l5,0 0,5 -5,0 0,-5z M27,212l5,0 0,5 -5,0 0,-5z M32,212l5,0 0,5 -5,0 0,-5z M42,212l5,0 0,5 -5,0 0,-5z M52,212l5,0 0,5 -5,0 0,-5z M62,212l5,0 0,5 -5,0 0,-5z M77,212l5,0 0,5 -5,0 0,-5z M82,212l5,0 0,5 -5,0 0,-5z M87,212l5,0 0,5 -5,0 0,-5z M97,212l5,0 0,5 -5,0 0,-5z M102,212l5,0 0,5 -5,0 0,-5z M112,212l5,0 0,5 -5,0 0,-5z M122,212l5,0 0,5 -5,0 0,-5z M132,212l5,0 0,5 -5,0 0,-5z M137,212l5,0 0,5 -5,0 0,-5z M142,212l5,0 0,5 -5,0 0,-5z M147,212l5,0 0,5 -5,0 0,-5z M157,212l5,0 0,5 -5,0 0,-5z M162,212l5,0 0,5 -5,0 0,-5z M182,212l5,0 0,5 -5,0 0,-5z M202,212l5,0 0,5 -5,0 0,-5z M212,212l5,0 0,5 -5,0 0,-5z M222,212l5,0 0,5 -5,0 0,-5z M232,212l5,0 0,5 -5,0 0,-5z M242,212l5,0 0,5 -5,0 0,-5z M2,217l5,0 0,5 -5,0 0,-5z M32,217l5,0 0,5 -5,0 0,-5z M42,217l5,0 0,5 -5,0 0,-5z M67,217l5,0 0,5 -5,0 0,-5z M72,217l5,0 0,5 -5,0 0,-5z M87,217l5,0 0,5 -5,0 0,-5z M92,217l5,0 0,5 -5,0 0,-5z M112,217l5,0 0,5 -5,0 0,-5z M132,217l5,0 0,5 -5,0 0,-5z M142,217l5,0 0,5 -5,0 0,-5z M147,217l5,0 0,5 -5,0 0,-5z M157,217l5,0 0,5 -5,0 0,-5z M167,217l5,0 0,5 -5,0 0,-5z M172,217l5,0 0,5 -5,0 0,-5z M197,217l5,0 0,5 -5,0 0,-5z M202,217l5,0 0,5 -5,0 0,-5z M222,217l5,0 0,5 -5,0 0,-5z M2,222l5,0 0,5 -5,0 0,-5z M12,222l5,0 0,5 -5,0 0,-5z M17,222l5,0 0,5 -5,0 0,-5z M22,222l5,0 0,5 -5,0 0,-5z M32,222l5,0 0,5 -5,0 0,-5z M42,222l5,0 0,5 -5,0 0,-5z M62,222l5,0 0,5 -5,0 0,-5z M67,222l5,0 0,5 -5,0 0,-5z M72,222l5,0 0,5 -5,0 0,-5z M77,222l5,0 0,5 -5,0 0,-5z M82,222l5,0 0,5 -5,0 0,-5z M92,222l5,0 0,5 -5,0 0,-5z M112,222l5,0 0,5 -5,0 0,-5z M117,222l5,0 0,5 -5,0 0,-5z M122,222l5,0 0,5 -5,0 0,-5z M127,222l5,0 0,5 -5,0 0,-5z M132,222l5,0 0,5 -5,0 0,-5z M142,222l5,0 0,5 -5,0 0,-5z M157,222l5,0 0,5 -5,0 0,-5z M177,222l5,0 0,5 -5,0 0,-5z M182,222l5,0 0,5 -5,0 0,-5z M187,222l5,0 0,5 -5,0 0,-5z M192,222l5,0 0,5 -5,0 0,-5z M202,222l5,0 0,5 -5,0 0,-5z M207,222l5,0 0,5 -5,0 0,-5z M212,222l5,0 0,5 -5,0 0,-5z M217,222l5,0 0,5 -5,0 0,-5z M222,222l5,0 0,5 -5,0 0,-5z M2,227l5,0 0,5 -5,0 0,-5z M12,227l5,0 0,5 -5,0 0,-5z M17,227l5,0 0,5 -5,0 0,-5z M22,227l5,0 0,5 -5,0 0,-5z M32,227l5,0 0,5 -5,0 0,-5z M42,227l5,0 0,5 -5,0 0,-5z M57,227l5,0 0,5 -5,0 0,-5z M62,227l5,0 0,5 -5,0 0,-5z M67,227l5,0 0,5 -5,0 0,-5z M72,227l5,0 0,5 -5,0 0,-5z M82,227l5,0 0,5 -5,0 0,-5z M92,227l5,0 0,5 -5,0 0,-5z M102,227l5,0 0,5 -5,0 0,-5z M127,227l5,0 0,5 -5,0 0,-5z M142,227l5,0 0,5 -5,0 0,-5z M147,227l5,0 0,5 -5,0 0,-5z M152,227l5,0 0,5 -5,0 0,-5z M167,227l5,0 0,5 -5,0 0,-5z M172,227l5,0 0,5 -5,0 0,-5z M187,227l5,0 0,5 -5,0 0,-5z M192,227l5,0 0,5 -5,0 0,-5z M197,227l5,0 0,5 -5,0 0,-5z M207,227l5,0 0,5 -5,0 0,-5z M212,227l5,0 0,5 -5,0 0,-5z M217,227l5,0 0,5 -5,0 0,-5z M232,227l5,0 0,5 -5,0 0,-5z M242,227l5,0 0,5 -5,0 0,-5z M2,232l5,0 0,5 -5,0 0,-5z M12,232l5,0 0,5 -5,0 0,-5z M17,232l5,0 0,5 -5,0 0,-5z M22,232l5,0 0,5 -5,0 0,-5z M32,232l5,0 0,5 -5,0 0,-5z M52,232l5,0 0,5 -5,0 0,-5z M72,232l5,0 0,5 -5,0 0,-5z M82,232l5,0 0,5 -5,0 0,-5z M87,232l5,0 0,5 -5,0 0,-5z M97,232l5,0 0,5 -5,0 0,-5z M102,232l5,0 0,5 -5,0 0,-5z M107,232l5,0 0,5 -5,0 0,-5z M112,232l5,0 0,5 -5,0 0,-5z M122,232l5,0 0,5 -5,0 0,-5z M137,232l5,0 0,5 -5,0 0,-5z M147,232l5,0 0,5 -5,0 0,-5z M167,232l5,0 0,5 -5,0 0,-5z M172,232l5,0 0,5 -5,0 0,-5z M177,232l5,0 0,5 -5,0 0,-5z M187,232l5,0 0,5 -5,0 0,-5z M197,232l5,0 0,5 -5,0 0,-5z M207,232l5,0 0,5 -5,0 0,-5z M217,232l5,0 0,5 -5,0 0,-5z M222,232l5,0 0,5 -5,0 0,-5z M232,232l5,0 0,5 -5,0 0,-5z M237,232l5,0 0,5 -5,0 0,-5z M2,237l5,0 0,5 -5,0 0,-5z M32,237l5,0 0,5 -5,0 0,-5z M52,237l5,0 0,5 -5,0 0,-5z M67,237l5,0 0,5 -5,0 0,-5z M82,237l5,0 0,5 -5,0 0,-5z M92,237l5,0 0,5 -5,0 0,-5z M112,237l5,0 0,5 -5,0 0,-5z M122,237l5,0 0,5 -5,0 0,-5z M127,237l5,0 0,5 -5,0 0,-5z M132,237l5,0 0,5 -5,0 0,-5z M137,237l5,0 0,5 -5,0 0,-5z M147,237l5,0 0,5 -5,0 0,-5z M152,237l5,0 0,5 -5,0 0,-5z M162,237l5,0 0,5 -5,0 0,-5z M167,237l5,0 0,5 -5,0 0,-5z M172,237l5,0 0,5 -5,0 0,-5z M187,237l5,0 0,5 -5,0 0,-5z M207,237l5,0 0,5 -5,0 0,-5z M212,237l5,0 0,5 -5,0 0,-5z M232,237l5,0 0,5 -5,0 0,-5z M237,237l5,0 0,5 -5,0 0,-5z M242,237l5,0 0,5 -5,0 0,-5z M2,242l5,0 0,5 -5,0 0,-5z M7,242l5,0 0,5 -5,0 0,-5z M12,242l5,0 0,5 -5,0 0,-5z M17,242l5,0 0,5 -5,0 0,-5z M22,242l5,0 0,5 -5,0 0,-5z M27,242l5,0 0,5 -5,0 0,-5z M32,242l5,0 0,5 -5,0 0,-5z M42,242l5,0 0,5 -5,0 0,-5z M47,242l5,0 0,5 -5,0 0,-5z M67,242l5,0 0,5 -5,0 0,-5z M77,242l5,0 0,5 -5,0 0,-5z M82,242l5,0 0,5 -5,0 0,-5z M97,242l5,0 0,5 -5,0 0,-5z M112,242l5,0 0,5 -5,0 0,-5z M117,242l5,0 0,5 -5,0 0,-5z M127,242l5,0 0,5 -5,0 0,-5z M132,242l5,0 0,5 -5,0 0,-5z M137,242l5,0 0,5 -5,0 0,-5z M142,242l5,0 0,5 -5,0 0,-5z M152,242l5,0 0,5 -5,0 0,-5z M162,242l5,0 0,5 -5,0 0,-5z M172,242l5,0 0,5 -5,0 0,-5z M177,242l5,0 0,5 -5,0 0,-5z M182,242l5,0 0,5 -5,0 0,-5z M192,242l5,0 0,5 -5,0 0,-5z M202,242l5,0 0,5 -5,0 0,-5z M207,242l5,0 0,5 -5,0 0,-5z M217,242l5,0 0,5 -5,0 0,-5z M222,242l5,0 0,5 -5,0 0,-5z M227,242l5,0 0,5 -5,0 0,-5z M242,242l5,0 0,5 -5,0 0,-5z " stroke="transparent" fill="black"></path></svg></div>
          <a id="qr-url-preview" href="https://blob:https://0q3pgpd0iky9alrjgxn8mz83vmwiyumgby5rzvehncjrloyzeo-h1033611866.scf.usercontent.goog/e22f8f2b-8f23-48f8-9156-12beb87dca0b" target="_blank" rel="noopener noreferrer" class="mt-2.5 max-w-full truncate text-[11px] font-semibold text-teal-700 underline hover:text-teal-900">https://blob:https://0q3pgpd0iky9alrjgxn8mz83vmwiyumgby5rzvehncjrloyzeo-h1033611866.scf.usercontent.goog/e22f8f2b-8f23-48f8-9156-12beb87dca0b</a>
        </div>

        <div class="space-y-2 text-left">
          <label for="qr-custom-url" class="block text-xs font-bold text-slate-700">수업용 배포 링크 입력</label>
          <div class="flex gap-2">
            <input id="qr-custom-url" type="url" placeholder="https://실제-배포-주소.com" class="flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
            <button id="qr-update-btn" class="rounded-xl bg-teal-600 px-3.5 py-2 text-xs font-bold text-white hover:bg-teal-700">적용</button>
          </div>
          <p class="text-[11px] text-slate-500">
            웹에 올린 주소를 입력하고 적용(또는 Enter)을 누르면 QR코드가 즉시 바뀝니다.
          </p>
        </div>

        <div class="grid grid-cols-2 gap-2 pt-1">
          <button id="qr-download-btn" class="inline-flex items-center justify-center gap-1.5 rounded-xl bg-slate-800 px-3 py-2.5 text-xs font-bold text-white hover:bg-slate-900">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="download" class="lucide lucide-download h-4 w-4"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" x2="12" y1="15" y2="3"></line></svg>
            QR 이미지 저장
          </button>
          <button id="html-download-btn" class="inline-flex items-center justify-center gap-1.5 rounded-xl bg-teal-600 px-3 py-2.5 text-xs font-bold text-white hover:bg-teal-700">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="file-code-2" class="lucide lucide-file-code-2 h-4 w-4"><path d="M4 22h14a2 2 0 0 0 2-2V7l-5-5H6a2 2 0 0 0-2 2v4"></path><path d="M14 2v4a2 2 0 0 0 2 2h4"></path><path d="m5 12-3 3 3 3"></path><path d="m9 18 3-3-3-3"></path></svg>
            HTML 파일 저장
          </button>
        </div>
        <button id="qr-close-footer-btn" class="w-full rounded-xl border border-slate-200 px-4 py-2 text-xs font-bold text-slate-600 hover:bg-slate-50">
          닫기
        </button>
      </div>
    </div>
  </div>

  <!-- MODAL 3: Import Student Result Codes -->
  <div id="import-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/50 p-4 backdrop-blur-sm">
    <div class="glass-card relative w-full max-w-md rounded-3xl bg-white p-6 shadow-2xl">
      <button id="close-import-modal-btn" class="absolute right-4 top-4 rounded-full p-2 text-slate-400 hover:bg-slate-100 hover:text-slate-700">
        <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="x" class="lucide lucide-x h-5 w-5"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
      </button>
      <div class="space-y-4">
        <h3 class="text-lg font-extrabold text-slate-900">학생 결과 코드 합산하기</h3>
        <p class="text-xs leading-relaxed text-slate-600">
          각자 스마트폰(QR코드)으로 참여한 학생들이 복사한 결과 코드(예: <code class="rounded bg-slate-100 px-1 py-0.5 font-mono">김민준:value</code>)를 줄바꿈으로 붙여넣으면 우리 학급 순위에 한 번에 합산됩니다.
        </p>
        <textarea id="import-textarea" rows="5" placeholder="예시:
김서연:together
박지훈:need
이도현:impulse" class="w-full rounded-2xl border border-slate-300 p-3 text-xs font-mono text-slate-800 focus:border-teal-500 focus:outline-none focus:ring-2 focus:ring-teal-200"></textarea>
        <p id="import-feedback" class="hidden text-xs font-semibold"></p>
        <div class="flex justify-end gap-2">
          <button id="import-cancel-btn" class="rounded-xl border border-slate-200 px-4 py-2 text-xs font-bold text-slate-600 hover:bg-slate-50">취소</button>
          <button id="import-apply-btn" class="rounded-xl bg-teal-600 px-5 py-2 text-xs font-bold text-white hover:bg-teal-700">학급 결과에 합산</button>
        </div>
      </div>
    </div>
  </div>

  <!-- MODAL 4: Page Detail Editor Modal -->
  <div id="editor-modal" class="fixed inset-0 z-50 items-center justify-center bg-slate-900/50 p-4 backdrop-blur-sm hidden">
    <div class="glass-card relative flex max-h-[92vh] w-full max-w-2xl flex-col overflow-hidden rounded-3xl bg-white shadow-2xl">
      <div class="flex items-center justify-between border-b border-slate-200 px-6 py-4">
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">페이지 세부 사항 수정</h3>
          <p class="text-xs text-slate-500">제목, 문항, 소비 유형 설명을 수업에 맞게 자유롭게 바꿀 수 있어요.</p>
        </div>
        <button id="close-editor-modal-btn" class="rounded-full p-2 text-slate-400 hover:bg-slate-100 hover:text-slate-700">
          <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" data-lucide="x" class="lucide lucide-x h-5 w-5"><path d="M18 6 6 18"></path><path d="m6 6 12 12"></path></svg>
        </button>
      </div>

      <!-- Editor Tabs -->
      <div class="flex gap-2 border-b border-slate-200 bg-slate-50 px-6 py-2.5">
        <button data-etab="general" class="editor-tab rounded-xl bg-white px-3.5 py-1.5 text-xs font-bold text-slate-600 border border-slate-200">기본 정보</button>
        <button data-etab="questions" class="editor-tab rounded-xl bg-teal-600 px-3.5 py-1.5 text-xs font-bold text-white">15개 문항</button>
        <button data-etab="types" class="editor-tab rounded-xl bg-white px-3.5 py-1.5 text-xs font-bold text-slate-600 border border-slate-200">6가지 유형 설명</button>
      </div>

      <!-- Editor Body -->
      <div class="flex-1 overflow-y-auto p-6 space-y-5">
        <!-- Tab 1: General -->
        <div id="etab-general" class="space-y-4 hidden">
          <div>
            <label for="edit-subtitle" class="mb-1 block text-xs font-bold text-slate-700">상단 부제목 (학년/과목)</label>
            <input id="edit-subtitle" type="text" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
          <div>
            <label for="edit-title" class="mb-1 block text-xs font-bold text-slate-700">메인 제목</label>
            <input id="edit-title" type="text" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
          <div>
            <label for="edit-desc" class="mb-1 block text-xs font-bold text-slate-700">안내 문구</label>
            <textarea id="edit-desc" rows="3" class="w-full rounded-xl border border-slate-300 px-3.5 py-2 text-sm text-slate-800 focus:border-teal-500 focus:outline-none"></textarea>
          </div>
          <div>
            <p class="mb-2 text-xs font-bold text-slate-700">별점 평가 라벨 (1점 ~ 4점)</p>
            <div class="grid grid-cols-2 gap-2 sm:grid-cols-4">
              <input id="edit-star-1" type="text" class="rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800" placeholder="1점 라벨">
              <input id="edit-star-2" type="text" class="rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800" placeholder="2점 라벨">
              <input id="edit-star-3" type="text" class="rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800" placeholder="3점 라벨">
              <input id="edit-star-4" type="text" class="rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800" placeholder="4점 라벨">
            </div>
          </div>
        </div>

        <!-- Tab 2: Questions -->
        <div id="etab-questions" class="space-y-3">
          <p class="text-xs text-slate-500">각 문항의 질문 내용을 수정할 수 있습니다. (유형 배점 가중치는 유지됩니다)</p>
          <div id="editor-questions-list" class="space-y-2.5">
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q1</span>
            <input data-eq-idx="0" type="text" value="친구들이 요즘 많이 쓰거나 유행하는 물건을 보면 나도 사고 싶어진다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q2</span>
            <input data-eq-idx="1" type="text" value="물건을 사기 전에 &quot;지금 나에게 꼭 필요한가?&quot;를 먼저 생각해 보고 결정한다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q3</span>
            <input data-eq-idx="2" type="text" value="계획에 없던 물건이라도 매장에서 예쁘고 눈에 띄면 그 자리에서 바로 사는 편이다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q4</span>
            <input data-eq-idx="3" type="text" value="제품을 고를 때 지구 환경에 미치는 영향을 생각하며 친환경 마크나 탄소발자국 표시를 살펴본다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q5</span>
            <input data-eq-idx="4" type="text" value="남들과 똑같은 것보다는 나의 개성과 스타일을 멋지게 드러내는 브랜드나 디자인을 고른다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q6</span>
            <input data-eq-idx="5" type="text" value="용돈이 생기면 아껴 두기보다 지금의 즐거움을 위해 넉넉하게 쓰는 편이다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q7</span>
            <input data-eq-idx="6" type="text" value="SNS나 유튜브, 인플루언서 후기를 보고 추천 물건을 따라 구매한 적이 많다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q8</span>
            <input data-eq-idx="7" type="text" value="제품을 구입할 때 겉모습보다 기능과 가격 대비 성능(가성비)을 꼼꼼히 따진다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q9</span>
            <input data-eq-idx="8" type="text" value="기분이 좋거나 스트레스를 받을 때 쇼핑으로 기분 전환을 하며 쉽게 결제하는 편이다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q10</span>
            <input data-eq-idx="9" type="text" value="물건의 생산과 유통 과정이 공정하고 안전한지(원재료, 동물 보호, 윤리적 생산 등) 확인하고 구매한다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q11</span>
            <input data-eq-idx="10" type="text" value="구매한 물건이나 경험을 SNS에 사진으로 남기거나 친구들에게 자랑스럽게 공유한다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q12</span>
            <input data-eq-idx="11" type="text" value="사고 싶은 물건이 여러 개일 때 하나만 고르기보다 여유 있게 여러 개를 함께 구매한다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q13</span>
            <input data-eq-idx="12" type="text" value="사용한 뒤의 폐기 과정(재활용 가능 여부, 분리배출, 과대포장 여부)까지 고려하여 제품을 선택한다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q14</span>
            <input data-eq-idx="13" type="text" value="친구들과 어울릴 때 다 같이 인기 있는 브랜드 제품이나 유행템을 맞추면 더 뿌듯하다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q15</span>
            <input data-eq-idx="14" type="text" value="&quot;한정판&quot;이나 &quot;오늘만 할인&quot; 문구를 보면 고민할 새 없이 지금 바로 넉넉히 챙기고 싶다." class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none">
          </div>
        </div>
        </div>

        <!-- Tab 3: Types -->
        <div id="etab-types" class="space-y-4 hidden">
          <p class="text-xs text-slate-500">6가지 소비 유형의 이름, 한 줄 소개, 설명, 강점, 팁을 수정할 수 있습니다.</p>
          <div id="editor-types-list" class="space-y-4">
            <div class="rounded-2xl border border-blue-200 bg-blue-50 p-4 space-y-2.5">
              <div class="flex items-center gap-2">
                <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold bg-blue-100 text-blue-800">TGD-유행공감</span>
                <input data-et-key="together" data-et-field="name" type="text" value="함께 발견형" class="editor-t-input flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-bold text-slate-900" placeholder="유형 이름">
              </div>
              <input data-et-key="together" data-et-field="tagline" type="text" value="친구들과 좋은 것을 함께 나누고 발견하는 트렌드 레이더!" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 줄 소개">
              <textarea data-et-key="together" data-et-field="description" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="소비 스타일 설명">친구들이 쓰는 물건이나 요즘 인기 있는 아이템을 빠르게 알아보고 함께 즐기는 타입이에요. 주변의 생생한 후기와 트렌드를 잘 활용해서 실패 없는 선택을 할 때가 많아요.</textarea>
              <div class="grid gap-2 sm:grid-cols-2">
                <textarea data-et-key="together" data-et-field="strength" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="멋진 강점">좋은 정보와 유행을 금방 찾아내고, 또래 친구들과 공통의 관심사로 즐겁게 어울리는 친화력이 뛰어나요!</textarea>
                <textarea data-et-key="together" data-et-field="tip" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 걸음 팁">친구가 샀다고 해서 무조건 나에게도 맞는 건 아니에요. 결제 전에 "이건 내 취향과 생활에도 꼭 맞을까?" 한 번만 더 확인해 보세요.</textarea>
              </div>
            </div>
          
            <div class="rounded-2xl border border-amber-200 bg-amber-50 p-4 space-y-2.5">
              <div class="flex items-center gap-2">
                <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold bg-amber-100 text-amber-800">ABD-풍요행복</span>
                <input data-et-key="abundant" data-et-field="name" type="text" value="넉넉한 만족형" class="editor-t-input flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-bold text-slate-900" placeholder="유형 이름">
              </div>
              <input data-et-key="abundant" data-et-field="tagline" type="text" value="지금 이 순간의 즐거움을 넉넉하게 누리는 해피 바이러스!" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 줄 소개">
              <textarea data-et-key="abundant" data-et-field="description" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="소비 스타일 설명">용돈을 아끼기만 하기보다 지금 내가 누릴 수 있는 즐거움과 만족을 중요하게 생각하는 타입이에요. 사고 싶은 것을 넉넉히 챙기며 일상에서 큰 행복을 느껴요.</textarea>
              <div class="grid gap-2 sm:grid-cols-2">
                <textarea data-et-key="abundant" data-et-field="strength" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="멋진 강점">자신의 감정에 솔직하고, 작은 소비에서도 즐거움을 찾아내어 주변까지 밝게 만드는 긍정 에너지를 가지고 있어요!</textarea>
                <textarea data-et-key="abundant" data-et-field="tip" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 걸음 팁">매달 "이만큼은 저축, 이만큼은 자유롭게!"처럼 나만의 용돈 상한선을 정해두면 지금의 즐거움도 지키고 미래도 든든해져요.</textarea>
              </div>
            </div>
          
            <div class="rounded-2xl border border-pink-200 bg-pink-50 p-4 space-y-2.5">
              <div class="flex items-center gap-2">
                <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold bg-pink-100 text-pink-800">IMP-직감반짝</span>
                <input data-et-key="impulse" data-et-field="name" type="text" value="설렘 선택형" class="editor-t-input flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-bold text-slate-900" placeholder="유형 이름">
              </div>
              <input data-et-key="impulse" data-et-field="tagline" type="text" value="마음이 끌리는 순간을 놓치지 않는 반짝 직감러!" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 줄 소개">
              <textarea data-et-key="impulse" data-et-field="description" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="소비 스타일 설명">눈에 띄는 예쁜 물건이나 "오늘만 할인" 같은 특별한 기회를 보면 가슴이 두근거리며 빠르게 선택하는 타입이에요. 순간의 설렘을 행동으로 옮기는 추진력이 있어요.</textarea>
              <div class="grid gap-2 sm:grid-cols-2">
                <textarea data-et-key="impulse" data-et-field="strength" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="멋진 강점">결정이 빠르고 망설임이 적어 새로운 경험이나 재미있는 아이템을 남들보다 먼저 즐기는 편이에요!</textarea>
                <textarea data-et-key="impulse" data-et-field="tip" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 걸음 팁">마음에 드는 물건을 발견했을 때 장바구니에 하루만 담아두는 "24시간 멈춤 버튼"을 눌러보면 진짜 원했던 건지 쉽게 알 수 있어요.</textarea>
              </div>
            </div>
          
            <div class="rounded-2xl border border-violet-200 bg-violet-50 p-4 space-y-2.5">
              <div class="flex items-center gap-2">
                <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold bg-violet-100 text-violet-800">EXP-개성만점</span>
                <input data-et-key="express" data-et-field="name" type="text" value="나다움 표현형" class="editor-t-input flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-bold text-slate-900" placeholder="유형 이름">
              </div>
              <input data-et-key="express" data-et-field="tagline" type="text" value="나만의 색깔과 멋을 당당하게 보여주는 스타일리스트!" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 줄 소개">
              <textarea data-et-key="express" data-et-field="description" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="소비 스타일 설명">남들과 똑같은 물건보다는 내 개성과 취향이 잘 드러나는 디자인이나 브랜드를 고르는 타입이에요. 내가 좋아하는 스타일을 가꾸고 공유하는 데 큰 보람을 느껴요.</textarea>
              <div class="grid gap-2 sm:grid-cols-2">
                <textarea data-et-key="express" data-et-field="strength" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="멋진 강점">자신이 무엇을 좋아하고 어떤 모습일 때 빛나는지 잘 알며, 미적 감각과 자기표현 능력이 뛰어나요!</textarea>
                <textarea data-et-key="express" data-et-field="tip" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 걸음 팁">유명한 브랜드나 남들의 시선보다 "이게 정말 나다운가?"에 집중해 보면 적은 비용으로도 훨씬 멋진 스타일을 완성할 수 있어요.</textarea>
              </div>
            </div>
          
            <div class="rounded-2xl border border-emerald-200 bg-emerald-50 p-4 space-y-2.5">
              <div class="flex items-center gap-2">
                <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold bg-emerald-100 text-emerald-800">VAL-세상지킴</span>
                <input data-et-key="value" data-et-field="name" type="text" value="가치 살핌형" class="editor-t-input flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-bold text-slate-900" placeholder="유형 이름">
              </div>
              <input data-et-key="value" data-et-field="tagline" type="text" value="나와 지구, 우리 모두를 함께 생각하는 따뜻한 소비자!" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 줄 소개">
              <textarea data-et-key="value" data-et-field="description" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="소비 스타일 설명">물건의 가격이나 유행뿐만 아니라 인체에 안전한지, 지구 환경과 사회에 좋은 영향을 주는지 꼼꼼히 살피는 타입이에요. 소비를 통해 더 나은 세상을 만드는 데 관심이 많아요.</textarea>
              <div class="grid gap-2 sm:grid-cols-2">
                <textarea data-et-key="value" data-et-field="strength" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="멋진 강점">시야가 넓고 배려심이 깊으며, 성숙하고 책임감 있는 판단으로 주변 친구들에게도 좋은 본보기가 돼요!</textarea>
                <textarea data-et-key="value" data-et-field="tip" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 걸음 팁">모든 조건을 완벽하게 맞추려다 보면 고르는 게 피곤할 수 있어요. "오늘은 환경 마크 하나만 확인하자"처럼 가벼운 기준도 좋아요.</textarea>
              </div>
            </div>
          
            <div class="rounded-2xl border border-sky-200 bg-sky-50 p-4 space-y-2.5">
              <div class="flex items-center gap-2">
                <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold bg-sky-100 text-sky-800">NED-똑똑계획</span>
                <input data-et-key="need" data-et-field="name" type="text" value="필요 먼저형" class="editor-t-input flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-bold text-slate-900" placeholder="유형 이름">
              </div>
              <input data-et-key="need" data-et-field="tagline" type="text" value="꼭 필요한지 먼저 따져보는 합리적인 용돈 마스터!" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 줄 소개">
              <textarea data-et-key="need" data-et-field="description" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="소비 스타일 설명">물건을 사기 전에 "지금 내게 꼭 필요한가?", "가격 대비 성능이 좋은가?"를 먼저 생각하는 알뜰한 타입이에요. 충동에 흔들리지 않고 계획적으로 용돈을 잘 관리해요.</textarea>
              <div class="grid gap-2 sm:grid-cols-2">
                <textarea data-et-key="need" data-et-field="strength" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="멋진 강점">자기 조절 능력이 뛰어나고 합리적이어서 후회하는 소비가 적고, 원하는 큰 목표를 위해 돈을 잘 모을 수 있어요!</textarea>
                <textarea data-et-key="need" data-et-field="tip" rows="2" class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 걸음 팁">늘 꼼꼼하게 따지는 것도 멋지지만, 가끔은 열심히 생활한 나를 위해 작은 즐거움이나 소소한 선물을 허락해 주는 여유도 가져보세요.</textarea>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- Editor Footer -->
      <div class="flex flex-wrap items-center justify-between gap-2 border-t border-slate-200 bg-slate-50 px-6 py-3.5">
        <button id="editor-reset-btn" class="rounded-xl border border-rose-200 bg-rose-50 px-3.5 py-2 text-xs font-bold text-rose-700 hover:bg-rose-100">
          기본값으로 초기화
        </button>
        <div class="flex flex-wrap gap-2">
          <button id="editor-export-html-btn" class="rounded-xl border border-teal-300 bg-white px-3.5 py-2 text-xs font-bold text-teal-700 hover:bg-teal-50">
            수정본 HTML 저장
          </button>
          <button id="editor-save-btn" class="rounded-xl bg-teal-600 px-5 py-2 text-xs font-bold text-white shadow-sm hover:bg-teal-700">
            저장 및 적용
          </button>
        </div>
      </div>
    </div>
  </div>

  <script id="custom-config-data" type="application/json">{"meta":{"subtitle":"IV. 합리적인 소비생활","title":"나의 소비 유형은 무엇일까?","desc":"평소 물건을 고르고 용돈을 쓸 때 나의 모습은 어떤가요? 15가지 질문에 별(1~4개)로 답하면, 나의 소비 성향을 확인할 수 있어요!"},"starLabels":["전혀 아님","가끔 그럼","자주 그럼","항상 그럼"],"questions":["친구들이 요즘 많이 쓰거나 유행하는 물건을 보면 나도 사고 싶어진다.","물건을 사기 전에 \"지금 나에게 꼭 필요한가?\"를 먼저 생각해 보고 결정한다.","계획에 없던 물건이라도 매장에서 예쁘고 눈에 띄면 그 자리에서 바로 사는 편이다.","제품을 고를 때 지구 환경에 미치는 영향을 생각하며 친환경 마크나 탄소발자국 표시를 살펴본다.","남들과 똑같은 것보다는 나의 개성과 스타일을 멋지게 드러내는 브랜드나 디자인을 고른다.","용돈이 생기면 아껴 두기보다 지금의 즐거움을 위해 넉넉하게 쓰는 편이다.","SNS나 유튜브, 인플루언서 후기를 보고 추천 물건을 따라 구매한 적이 많다.","제품을 구입할 때 겉모습보다 기능과 가격 대비 성능(가성비)을 꼼꼼히 따진다.","기분이 좋거나 스트레스를 받을 때 쇼핑으로 기분 전환을 하며 쉽게 결제하는 편이다.","물건의 생산과 유통 과정이 공정하고 안전한지(원재료, 동물 보호, 윤리적 생산 등) 확인하고 구매한다.","구매한 물건이나 경험을 SNS에 사진으로 남기거나 친구들에게 자랑스럽게 공유한다.","사고 싶은 물건이 여러 개일 때 하나만 고르기보다 여유 있게 여러 개를 함께 구매한다.","사용한 뒤의 폐기 과정(재활용 가능 여부, 분리배출, 과대포장 여부)까지 고려하여 제품을 선택한다.","친구들과 어울릴 때 다 같이 인기 있는 브랜드 제품이나 유행템을 맞추면 더 뿌듯하다.","\"한정판\"이나 \"오늘만 할인\" 문구를 보면 고민할 새 없이 지금 바로 넉넉히 챙기고 싶다."],"types":{"together":{"name":"함께 발견형","tagline":"친구들과 좋은 것을 함께 나누고 발견하는 트렌드 레이더!","description":"친구들이 쓰는 물건이나 요즘 인기 있는 아이템을 빠르게 알아보고 함께 즐기는 타입이에요. 주변의 생생한 후기와 트렌드를 잘 활용해서 실패 없는 선택을 할 때가 많아요.","strength":"좋은 정보와 유행을 금방 찾아내고, 또래 친구들과 공통의 관심사로 즐겁게 어울리는 친화력이 뛰어나요!","tip":"친구가 샀다고 해서 무조건 나에게도 맞는 건 아니에요. 결제 전에 \"이건 내 취향과 생활에도 꼭 맞을까?\" 한 번만 더 확인해 보세요."},"abundant":{"name":"넉넉한 만족형","tagline":"지금 이 순간의 즐거움을 넉넉하게 누리는 해피 바이러스!","description":"용돈을 아끼기만 하기보다 지금 내가 누릴 수 있는 즐거움과 만족을 중요하게 생각하는 타입이에요. 사고 싶은 것을 넉넉히 챙기며 일상에서 큰 행복을 느껴요.","strength":"자신의 감정에 솔직하고, 작은 소비에서도 즐거움을 찾아내어 주변까지 밝게 만드는 긍정 에너지를 가지고 있어요!","tip":"매달 \"이만큼은 저축, 이만큼은 자유롭게!\"처럼 나만의 용돈 상한선을 정해두면 지금의 즐거움도 지키고 미래도 든든해져요."},"impulse":{"name":"설렘 선택형","tagline":"마음이 끌리는 순간을 놓치지 않는 반짝 직감러!","description":"눈에 띄는 예쁜 물건이나 \"오늘만 할인\" 같은 특별한 기회를 보면 가슴이 두근거리며 빠르게 선택하는 타입이에요. 순간의 설렘을 행동으로 옮기는 추진력이 있어요.","strength":"결정이 빠르고 망설임이 적어 새로운 경험이나 재미있는 아이템을 남들보다 먼저 즐기는 편이에요!","tip":"마음에 드는 물건을 발견했을 때 장바구니에 하루만 담아두는 \"24시간 멈춤 버튼\"을 눌러보면 진짜 원했던 건지 쉽게 알 수 있어요."},"express":{"name":"나다움 표현형","tagline":"나만의 색깔과 멋을 당당하게 보여주는 스타일리스트!","description":"남들과 똑같은 물건보다는 내 개성과 취향이 잘 드러나는 디자인이나 브랜드를 고르는 타입이에요. 내가 좋아하는 스타일을 가꾸고 공유하는 데 큰 보람을 느껴요.","strength":"자신이 무엇을 좋아하고 어떤 모습일 때 빛나는지 잘 알며, 미적 감각과 자기표현 능력이 뛰어나요!","tip":"유명한 브랜드나 남들의 시선보다 \"이게 정말 나다운가?\"에 집중해 보면 적은 비용으로도 훨씬 멋진 스타일을 완성할 수 있어요."},"value":{"name":"가치 살핌형","tagline":"나와 지구, 우리 모두를 함께 생각하는 따뜻한 소비자!","description":"물건의 가격이나 유행뿐만 아니라 인체에 안전한지, 지구 환경과 사회에 좋은 영향을 주는지 꼼꼼히 살피는 타입이에요. 소비를 통해 더 나은 세상을 만드는 데 관심이 많아요.","strength":"시야가 넓고 배려심이 깊으며, 성숙하고 책임감 있는 판단으로 주변 친구들에게도 좋은 본보기가 돼요!","tip":"모든 조건을 완벽하게 맞추려다 보면 고르는 게 피곤할 수 있어요. \"오늘은 환경 마크 하나만 확인하자\"처럼 가벼운 기준도 좋아요."},"need":{"name":"필요 먼저형","tagline":"꼭 필요한지 먼저 따져보는 합리적인 용돈 마스터!","description":"물건을 사기 전에 \"지금 내게 꼭 필요한가?\", \"가격 대비 성능이 좋은가?\"를 먼저 생각하는 알뜰한 타입이에요. 충동에 흔들리지 않고 계획적으로 용돈을 잘 관리해요.","strength":"자기 조절 능력이 뛰어나고 합리적이어서 후회하는 소비가 적고, 원하는 큰 목표를 위해 돈을 잘 모을 수 있어요!","tip":"늘 꼼꼼하게 따지는 것도 멋지지만, 가끔은 열심히 생활한 나를 위해 작은 즐거움이나 소소한 선물을 허락해 주는 여유도 가져보세요."}}}</script>
  <!-- Toast Notification -->
  <div id="toast" class="pointer-events-none fixed bottom-5 left-1/2 z-50 -translate-x-1/2 rounded-full bg-slate-900 px-5 py-2.5 text-xs font-bold text-white shadow-lg transition-all duration-300 opacity-0 translate-y-4">수정 사항이 저장되어 페이지에 바로 적용되었습니다!</div>

  <script>
    // ==========================================
    // 1. 6 Consumer Types (Refined for 8th Graders)
    // ==========================================
    const CONSUMER_TYPES = {
      together: {
        id: 'together',
        name: '함께 발견형',
        mbtiCode: 'TGD-유행공감',
        tagline: '친구들과 좋은 것을 함께 나누고 발견하는 트렌드 레이더!',
        hashtags: ['#인싸템레이더', '#공감소비', '#후기꼼꼼'],
        color: '#3b82f6',
        bgSoft: 'bg-blue-50',
        borderSoft: 'border-blue-200',
        textStrong: 'text-blue-700',
        badgeClass: 'bg-blue-100 text-blue-800',
        description: '친구들이 쓰는 물건이나 요즘 인기 있는 아이템을 빠르게 알아보고 함께 즐기는 타입이에요. 주변의 생생한 후기와 트렌드를 잘 활용해서 실패 없는 선택을 할 때가 많아요.',
        strength: '좋은 정보와 유행을 금방 찾아내고, 또래 친구들과 공통의 관심사로 즐겁게 어울리는 친화력이 뛰어나요!',
        tip: '친구가 샀다고 해서 무조건 나에게도 맞는 건 아니에요. 결제 전에 "이건 내 취향과 생활에도 꼭 맞을까?" 한 번만 더 확인해 보세요.',
        svg: `<svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#dbeafe"/><circle cx="45" cy="54" r="18" fill="#3b82f6"/><circle cx="77" cy="58" r="16" fill="#60a5fa"/><circle cx="40" cy="51" r="2.5" fill="#fff"/><circle cx="50" cy="51" r="2.5" fill="#fff"/><path d="M40 59 Q45 64 50 59" stroke="#fff" stroke-width="2.5" fill="none" stroke-linecap="round"/><circle cx="73" cy="55" r="2.3" fill="#fff"/><circle cx="81" cy="55" r="2.3" fill="#fff"/><path d="M72 63 Q77 67 82 63" stroke="#fff" stroke-width="2.3" fill="none" stroke-linecap="round"/><path d="M55 30 L58 24 L61 30 L67 33 L61 36 L58 42 L55 36 L49 33 Z" fill="#f59e0b"/></svg>`
      },
      abundant: {
        id: 'abundant',
        name: '넉넉한 만족형',
        mbtiCode: 'ABD-풍요행복',
        tagline: '지금 이 순간의 즐거움을 넉넉하게 누리는 해피 바이러스!',
        hashtags: ['#오늘의행복', '#여유로운소비', '#기분충전'],
        color: '#f59e0b',
        bgSoft: 'bg-amber-50',
        borderSoft: 'border-amber-200',
        textStrong: 'text-amber-700',
        badgeClass: 'bg-amber-100 text-amber-800',
        description: '용돈을 아끼기만 하기보다 지금 내가 누릴 수 있는 즐거움과 만족을 중요하게 생각하는 타입이에요. 사고 싶은 것을 넉넉히 챙기며 일상에서 큰 행복을 느껴요.',
        strength: '자신의 감정에 솔직하고, 작은 소비에서도 즐거움을 찾아내어 주변까지 밝게 만드는 긍정 에너지를 가지고 있어요!',
        tip: '매달 "이만큼은 저축, 이만큼은 자유롭게!"처럼 나만의 용돈 상한선을 정해두면 지금의 즐거움도 지키고 미래도 든든해져요.',
        svg: `<svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#fef3c7"/><rect x="30" y="42" width="60" height="48" rx="14" fill="#f59e0b"/><path d="M42 42 C42 28, 78 28, 78 42" stroke="#d97706" stroke-width="5" fill="none"/><circle cx="49" cy="62" r="3" fill="#fff"/><circle cx="71" cy="62" r="3" fill="#fff"/><path d="M52 72 Q60 79 68 72" stroke="#fff" stroke-width="3" fill="none" stroke-linecap="round"/><circle cx="88" cy="34" r="8" fill="#fbbf24"/></svg>`
      },
      impulse: {
        id: 'impulse',
        name: '설렘 선택형',
        mbtiCode: 'IMP-직감반짝',
        tagline: '마음이 끌리는 순간을 놓치지 않는 반짝 직감러!',
        hashtags: ['#첫눈에반함', '#빠른결정', '#설렘가득'],
        color: '#ec4899',
        bgSoft: 'bg-pink-50',
        borderSoft: 'border-pink-200',
        textStrong: 'text-pink-700',
        badgeClass: 'bg-pink-100 text-pink-800',
        description: '눈에 띄는 예쁜 물건이나 "오늘만 할인" 같은 특별한 기회를 보면 가슴이 두근거리며 빠르게 선택하는 타입이에요. 순간의 설렘을 행동으로 옮기는 추진력이 있어요.',
        strength: '결정이 빠르고 망설임이 적어 새로운 경험이나 재미있는 아이템을 남들보다 먼저 즐기는 편이에요!',
        tip: '마음에 드는 물건을 발견했을 때 장바구니에 하루만 담아두는 "24시간 멈춤 버튼"을 눌러보면 진짜 원했던 건지 쉽게 알 수 있어요.',
        svg: `<svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#fce7f3"/><path d="M60 28 L68 48 L90 50 L73 64 L78 86 L60 74 L42 86 L47 64 L30 50 L52 48 Z" fill="#ec4899"/><circle cx="53" cy="57" r="2.8" fill="#fff"/><circle cx="67" cy="57" r="2.8" fill="#fff"/><path d="M55 66 Q60 70 65 66" stroke="#fff" stroke-width="2.5" fill="none" stroke-linecap="round"/></svg>`
      },
      express: {
        id: 'express',
        name: '나다움 표현형',
        mbtiCode: 'EXP-개성만점',
        tagline: '나만의 색깔과 멋을 당당하게 보여주는 스타일리스트!',
        hashtags: ['#취향확실', '#나만의스타일', '#센스만점'],
        color: '#8b5cf6',
        bgSoft: 'bg-violet-50',
        borderSoft: 'border-violet-200',
        textStrong: 'text-violet-700',
        badgeClass: 'bg-violet-100 text-violet-800',
        description: '남들과 똑같은 물건보다는 내 개성과 취향이 잘 드러나는 디자인이나 브랜드를 고르는 타입이에요. 내가 좋아하는 스타일을 가꾸고 공유하는 데 큰 보람을 느껴요.',
        strength: '자신이 무엇을 좋아하고 어떤 모습일 때 빛나는지 잘 알며, 미적 감각과 자기표현 능력이 뛰어나요!',
        tip: '유명한 브랜드나 남들의 시선보다 "이게 정말 나다운가?"에 집중해 보면 적은 비용으로도 훨씬 멋진 스타일을 완성할 수 있어요.',
        svg: `<svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#ede9fe"/><rect x="34" y="34" width="52" height="52" rx="18" fill="#8b5cf6"/><path d="M40 46 L50 38 L60 46 L70 38 L80 46" stroke="#fde047" stroke-width="3.5" fill="none" stroke-linecap="round" stroke-linejoin="round"/><circle cx="50" cy="62" r="3" fill="#fff"/><circle cx="70" cy="62" r="3" fill="#fff"/><path d="M53 72 Q60 77 67 72" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"/></svg>`
      },
      value: {
        id: 'value',
        name: '가치 살핌형',
        mbtiCode: 'VAL-세상지킴',
        tagline: '나와 지구, 우리 모두를 함께 생각하는 따뜻한 소비자!',
        hashtags: ['#착한소비', '#친환경체크', '#신중한시선'],
        color: '#10b981',
        bgSoft: 'bg-emerald-50',
        borderSoft: 'border-emerald-200',
        textStrong: 'text-emerald-700',
        badgeClass: 'bg-emerald-100 text-emerald-800',
        description: '물건의 가격이나 유행뿐만 아니라 인체에 안전한지, 지구 환경과 사회에 좋은 영향을 주는지 꼼꼼히 살피는 타입이에요. 소비를 통해 더 나은 세상을 만드는 데 관심이 많아요.',
        strength: '시야가 넓고 배려심이 깊으며, 성숙하고 책임감 있는 판단으로 주변 친구들에게도 좋은 본보기가 돼요!',
        tip: '모든 조건을 완벽하게 맞추려다 보면 고르는 게 피곤할 수 있어요. "오늘은 환경 마크 하나만 확인하자"처럼 가벼운 기준도 좋아요.',
        svg: `<svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#d1fae5"/><circle cx="60" cy="62" r="30" fill="#10b981"/><path d="M60 32 C60 22, 76 20, 78 30 C70 36, 62 35, 60 32 Z" fill="#059669"/><circle cx="50" cy="60" r="3" fill="#fff"/><circle cx="70" cy="60" r="3" fill="#fff"/><path d="M52 71 Q60 77 68 71" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"/></svg>`
      },
      need: {
        id: 'need',
        name: '필요 먼저형',
        mbtiCode: 'NED-똑똑계획',
        tagline: '꼭 필요한지 먼저 따져보는 합리적인 용돈 마스터!',
        hashtags: ['#가성비최고', '#계획소비', '#실속만점'],
        color: '#0ea5e9',
        bgSoft: 'bg-sky-50',
        borderSoft: 'border-sky-200',
        textStrong: 'text-sky-700',
        badgeClass: 'bg-sky-100 text-sky-800',
        description: '물건을 사기 전에 "지금 내게 꼭 필요한가?", "가격 대비 성능이 좋은가?"를 먼저 생각하는 알뜰한 타입이에요. 충동에 흔들리지 않고 계획적으로 용돈을 잘 관리해요.',
        strength: '자기 조절 능력이 뛰어나고 합리적이어서 후회하는 소비가 적고, 원하는 큰 목표를 위해 돈을 잘 모을 수 있어요!',
        tip: '늘 꼼꼼하게 따지는 것도 멋지지만, 가끔은 열심히 생활한 나를 위해 작은 즐거움이나 소소한 선물을 허락해 주는 여유도 가져보세요.',
        svg: `<svg viewBox="0 0 120 120" class="w-full h-full"><circle cx="60" cy="60" r="54" fill="#e0f2fe"/><rect x="34" y="34" width="52" height="54" rx="12" fill="#0ea5e9"/><rect x="44" y="28" width="32" height="10" rx="5" fill="#0284c7"/><circle cx="50" cy="58" r="3" fill="#fff"/><circle cx="70" cy="58" r="3" fill="#fff"/><path d="M52 69 Q60 74 68 69" stroke="#fff" stroke-width="2.8" fill="none" stroke-linecap="round"/></svg>`
      }
    };

    const TYPE_KEYS = ['together', 'abundant', 'impulse', 'express', 'value', 'need'];

    // ==========================================
    // 2. 15 Checklist Questions
    // ==========================================
    const QUESTIONS = [
      { id: 1, text: '친구들이 요즘 많이 쓰거나 유행하는 물건을 보면 나도 사고 싶어진다.', weights: { together: 1 } },
      { id: 2, text: '물건을 사기 전에 "지금 나에게 꼭 필요한가?"를 먼저 생각해 보고 결정한다.', weights: { need: 1 } },
      { id: 3, text: '계획에 없던 물건이라도 매장에서 예쁘고 눈에 띄면 그 자리에서 바로 사는 편이다.', weights: { impulse: 1 } },
      { id: 4, text: '제품을 고를 때 지구 환경에 미치는 영향을 생각하며 친환경 마크나 탄소발자국 표시를 살펴본다.', weights: { value: 1 } },
      { id: 5, text: '남들과 똑같은 것보다는 나의 개성과 스타일을 멋지게 드러내는 브랜드나 디자인을 고른다.', weights: { express: 1 } },
      { id: 6, text: '용돈이 생기면 아껴 두기보다 지금의 즐거움을 위해 넉넉하게 쓰는 편이다.', weights: { abundant: 1 } },
      { id: 7, text: 'SNS나 유튜브, 인플루언서 후기를 보고 추천 물건을 따라 구매한 적이 많다.', weights: { together: 1 } },
      { id: 8, text: '제품을 구입할 때 겉모습보다 기능과 가격 대비 성능(가성비)을 꼼꼼히 따진다.', weights: { need: 1 } },
      { id: 9, text: '기분이 좋거나 스트레스를 받을 때 쇼핑으로 기분 전환을 하며 쉽게 결제하는 편이다.', weights: { impulse: 1 } },
      { id: 10, text: '물건의 생산과 유통 과정이 공정하고 안전한지(원재료, 동물 보호, 윤리적 생산 등) 확인하고 구매한다.', weights: { value: 1 } },
      { id: 11, text: '구매한 물건이나 경험을 SNS에 사진으로 남기거나 친구들에게 자랑스럽게 공유한다.', weights: { express: 1 } },
      { id: 12, text: '사고 싶은 물건이 여러 개일 때 하나만 고르기보다 여유 있게 여러 개를 함께 구매한다.', weights: { abundant: 1 } },
      { id: 13, text: '사용한 뒤의 폐기 과정(재활용 가능 여부, 분리배출, 과대포장 여부)까지 고려하여 제품을 선택한다.', weights: { value: 0.85, need: 0.4 } },
      { id: 14, text: '친구들과 어울릴 때 다 같이 인기 있는 브랜드 제품이나 유행템을 맞추면 더 뿌듯하다.', weights: { together: 0.75, express: 0.5 } },
      { id: 15, text: '"한정판"이나 "오늘만 할인" 문구를 보면 고민할 새 없이 지금 바로 넉넉히 챙기고 싶다.', weights: { impulse: 0.75, abundant: 0.5 } }
    ];

    const STAR_LABELS = [
      { score: 1, stars: '★☆☆☆', label: '전혀 아님' },
      { score: 2, stars: '★★☆☆', label: '가끔 그럼' },
      { score: 3, stars: '★★★☆', label: '자주 그럼' },
      { score: 4, stars: '★★★★', label: '항상 그럼' }
    ];

    const SAMPLE_CLASS_DATA = [
      ...Array(7).fill(null).map((_, i) => ({ name: `학생${i+1}`, type: 'together' })),
      ...Array(6).fill(null).map((_, i) => ({ name: `학생${i+8}`, type: 'need' })),
      ...Array(5).fill(null).map((_, i) => ({ name: `학생${i+14}`, type: 'impulse' })),
      ...Array(4).fill(null).map((_, i) => ({ name: `학생${i+19}`, type: 'value' })),
      ...Array(4).fill(null).map((_, i) => ({ name: `학생${i+23}`, type: 'express' })),
      ...Array(2).fill(null).map((_, i) => ({ name: `학생${i+27}`, type: 'abundant' }))
    ];

    // ==========================================
    // 3. App State
    // ==========================================
    const STORAGE_KEY = 'consumption_mbti_class_records_v1';
    const STORAGE_MODE_KEY = 'consumption_mbti_is_sample_v1';
    const CONFIG_STORAGE_KEY = 'consumption_mbti_custom_config_v1';

    const DEFAULT_META = {
      subtitle: '중2 경제·가정 소비 성향 테스트',
      title: '나의 소비 유형은 무엇일까?',
      desc: '평소 물건을 고르고 용돈을 쓸 때 나의 모습은 어떤가요? 15가지 질문에 별(1~4개)로 답하면, 나의 소비 성향을 6가지 귀여운 유형 중 하나로 알려주고 우리 반 친구들의 순위도 함께 확인할 수 있어요!'
    };
    const DEFAULT_STAR_LABELS = STAR_LABELS.map(s => s.label);
    const DEFAULT_QUESTIONS = QUESTIONS.map(q => q.text);
    const DEFAULT_TYPES = {};
    TYPE_KEYS.forEach(k => {
      const t = CONSUMER_TYPES[k];
      DEFAULT_TYPES[k] = {
        name: t.name,
        tagline: t.tagline,
        description: t.description,
        strength: t.strength,
        tip: t.tip
      };
    });

    let appMeta = { ...DEFAULT_META };

    function getCurrentConfigObject() {
      const typesObj = {};
      TYPE_KEYS.forEach(k => {
        const t = CONSUMER_TYPES[k];
        typesObj[k] = {
          name: t.name,
          tagline: t.tagline,
          description: t.description,
          strength: t.strength,
          tip: t.tip
        };
      });
      return {
        meta: { ...appMeta },
        starLabels: STAR_LABELS.map(s => s.label),
        questions: QUESTIONS.map(q => q.text),
        types: typesObj
      };
    }

    function applyConfigObject(cfg) {
      if (!cfg || typeof cfg !== 'object') return;
      if (cfg.meta) {
        appMeta.subtitle = cfg.meta.subtitle || DEFAULT_META.subtitle;
        appMeta.title = cfg.meta.title || DEFAULT_META.title;
        appMeta.desc = cfg.meta.desc || DEFAULT_META.desc;
      }
      if (Array.isArray(cfg.starLabels) && cfg.starLabels.length === 4) {
        cfg.starLabels.forEach((lbl, idx) => {
          if (lbl && lbl.trim()) STAR_LABELS[idx].label = lbl.trim();
        });
      }
      if (Array.isArray(cfg.questions) && cfg.questions.length === QUESTIONS.length) {
        cfg.questions.forEach((txt, idx) => {
          if (txt && txt.trim()) QUESTIONS[idx].text = txt.trim();
        });
      }
      if (cfg.types) {
        TYPE_KEYS.forEach(k => {
          if (cfg.types[k]) {
            const src = cfg.types[k];
            if (src.name) CONSUMER_TYPES[k].name = src.name;
            if (src.tagline) CONSUMER_TYPES[k].tagline = src.tagline;
            if (src.description) CONSUMER_TYPES[k].description = src.description;
            if (src.strength) CONSUMER_TYPES[k].strength = src.strength;
            if (src.tip) CONSUMER_TYPES[k].tip = src.tip;
          }
        });
      }
      renderAppTexts();
    }

    function renderAppTexts() {
      document.title = appMeta.title;
      document.getElementById('header-subtitle').textContent = appMeta.subtitle;
      document.getElementById('header-title').textContent = appMeta.title;
      document.getElementById('intro-title').textContent = appMeta.title;
      document.getElementById('intro-desc').textContent = appMeta.desc;
      const starGrid = document.getElementById('star-guide-grid');
      if (starGrid) {
        starGrid.innerHTML = STAR_LABELS.map(opt => `
          <div class="rounded-lg bg-white px-2.5 py-1.5 border border-amber-100">
            <span class="font-bold text-amber-500">${opt.stars}</span> ${opt.label}
          </div>
        `).join('');
      }
      renderIntroTypes();
      if (state.view === 'quiz') {
        state.quizViewMode === 'single' ? renderSingleQuestion() : renderAllQuestions();
      } else if (state.view === 'result') {
        renderResultView();
      } else if (state.view === 'class') {
        renderClassDashboard();
      }
    }

    function loadCustomConfig() {
      try {
        const saved = localStorage.getItem(CONFIG_STORAGE_KEY);
        if (saved) {
          applyConfigObject(JSON.parse(saved));
          return;
        }
      } catch (e) {}
      try {
        const embeddedEl = document.getElementById('custom-config-data');
        if (embeddedEl && embeddedEl.textContent.trim() && embeddedEl.textContent.trim() !== '{}') {
          applyConfigObject(JSON.parse(embeddedEl.textContent));
        }
      } catch (e) {}
    }

    function exportConfiguredHtml() {
      const cfgEl = document.getElementById('custom-config-data');
      if (cfgEl) {
        cfgEl.textContent = JSON.stringify(getCurrentConfigObject());
      }
      const htmlContent = '<!DOCTYPE html>\n' + document.documentElement.outerHTML;
      const blob = new Blob([htmlContent], { type: 'text/html;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = '나의_소비유형_체크리스트.html';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('수정 사항이 반영된 HTML 파일이 저장되었습니다!');
    }

    const state = {
      view: 'intro', // 'intro' | 'quiz' | 'result' | 'class'
      studentName: '',
      answers: {}, // { questionId: 1..4 }
      currentQIndex: 0,
      quizViewMode: 'single', // 'single' | 'all'
      lastResult: null, // { name, primaryType, secondaryType, normalizedScores }
      classRecords: [],
      isSampleData: false,
      myChart: null,
      classChart: null
    };

    function loadClassRecords() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        const isSample = localStorage.getItem(STORAGE_MODE_KEY);
        if (raw) {
          const parsed = JSON.parse(raw);
          if (Array.isArray(parsed) && parsed.length > 0) {
            state.classRecords = parsed;
            state.isSampleData = isSample === 'true';
            return;
          }
        }
      } catch (e) {}
      // Default rich initial state with sample class data so dashboard is immediately usable
      state.classRecords = [...SAMPLE_CLASS_DATA];
      state.isSampleData = true;
      saveClassRecords();
    }

    function saveClassRecords() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state.classRecords));
        localStorage.setItem(STORAGE_MODE_KEY, state.isSampleData ? 'true' : 'false');
      } catch (e) {}
    }

    // ==========================================
    // 4. Navigation & Helpers
    // ==========================================
    function showView(viewName) {
      state.view = viewName;
      ['intro', 'quiz', 'result', 'class'].forEach(v => {
        const el = document.getElementById(`view-${v}`);
        if (el) el.classList.toggle('hidden', v !== viewName);
      });

      const quizTab = document.getElementById('nav-quiz-btn');
      const classTab = document.getElementById('nav-class-btn');
      if (viewName === 'class') {
        classTab.className = 'nav-tab rounded-lg px-2.5 py-1.5 text-xs font-semibold transition sm:px-3 sm:text-sm bg-teal-50 text-teal-700';
        quizTab.className = 'nav-tab rounded-lg px-2.5 py-1.5 text-xs font-semibold transition sm:px-3 sm:text-sm text-slate-600 hover:bg-slate-100';
        renderClassDashboard();
      } else {
        quizTab.className = 'nav-tab rounded-lg px-2.5 py-1.5 text-xs font-semibold transition sm:px-3 sm:text-sm bg-teal-50 text-teal-700';
        classTab.className = 'nav-tab rounded-lg px-2.5 py-1.5 text-xs font-semibold transition sm:px-3 sm:text-sm text-slate-600 hover:bg-slate-100';
      }
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg;
      toast.classList.remove('opacity-0', 'translate-y-4');
      toast.classList.add('opacity-100', 'translate-y-0');
      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-4');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2400);
    }

    // ==========================================
    // 5. Intro Types Preview & Modal
    // ==========================================
    function renderIntroTypes() {
      const grid = document.getElementById('intro-types-grid');
      grid.innerHTML = TYPE_KEYS.map(key => {
        const t = CONSUMER_TYPES[key];
        return `
          <button data-type-id="${t.id}" class="intro-type-card type-pill flex items-center gap-3 rounded-2xl border ${t.borderSoft} ${t.bgSoft} p-3 text-left">
            <div class="h-11 w-11 shrink-0">${t.svg}</div>
            <div class="min-w-0">
              <p class="text-xs font-extrabold ${t.textStrong} truncate">${t.name}</p>
              <p class="text-[11px] text-slate-600 truncate">${t.hashtags[0]}</p>
            </div>
          </button>
        `;
      }).join('');

      grid.querySelectorAll('.intro-type-card').forEach(btn => {
        btn.addEventListener('click', () => openTypeModal(btn.dataset.typeId));
      });
    }

    function openTypeModal(typeId, rankInfo = null) {
      const t = CONSUMER_TYPES[typeId];
      if (!t) return;
      const body = document.getElementById('type-modal-body');
      const isMine = state.lastResult && state.lastResult.primaryType === typeId;

      body.innerHTML = `
        <div class="flex items-center gap-4">
          <div class="h-20 w-20 shrink-0">${t.svg}</div>
          <div>
            <div class="flex flex-wrap items-center gap-1.5 mb-1">
              <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold ${t.badgeClass}">${t.mbtiCode}</span>
              ${isMine ? '<span class="rounded-full bg-teal-600 px-2.5 py-0.5 text-[11px] font-bold text-white">나의 유형</span>' : ''}
              ${rankInfo ? `<span class="rounded-full bg-slate-100 px-2.5 py-0.5 text-[11px] font-bold text-slate-700">${rankInfo}</span>` : ''}
            </div>
            <h3 class="text-xl font-extrabold text-slate-900">${t.name}</h3>
            <p class="text-xs font-semibold ${t.textStrong} mt-0.5">${t.tagline}</p>
          </div>
        </div>
        <div class="flex flex-wrap gap-1.5">
          ${t.hashtags.map(tag => `<span class="rounded-full bg-slate-100 px-2.5 py-1 text-xs font-semibold text-slate-600">${tag}</span>`).join('')}
        </div>
        <div class="rounded-2xl ${t.bgSoft} border ${t.borderSoft} p-4 space-y-2">
          <h4 class="text-xs font-extrabold ${t.textStrong}">어떤 소비 스타일인가요?</h4>
          <p class="text-sm leading-relaxed text-slate-700">${t.description}</p>
        </div>
        <div class="rounded-2xl bg-emerald-50 border border-emerald-200 p-4 space-y-1">
          <h4 class="text-xs font-extrabold text-emerald-800">이 유형의 멋진 강점</h4>
          <p class="text-sm leading-relaxed text-emerald-900">${t.strength}</p>
        </div>
        <div class="rounded-2xl bg-amber-50 border border-amber-200 p-4 space-y-1">
          <h4 class="text-xs font-extrabold text-amber-800">더 똑똑한 소비를 위한 팁</h4>
          <p class="text-sm leading-relaxed text-amber-950">${t.tip}</p>
        </div>
      `;

      const modal = document.getElementById('type-detail-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeTypeModal() {
      const modal = document.getElementById('type-detail-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ==========================================
    // 6. Quiz Rendering & Interaction
    // ==========================================
    function updateQuizProgress() {
      const answeredCount = Object.keys(state.answers).length;
      const pct = state.quizViewMode === 'single'
        ? ((state.currentQIndex + 1) / QUESTIONS.length) * 100
        : (answeredCount / QUESTIONS.length) * 100;

      document.getElementById('quiz-progress-label').textContent =
        state.quizViewMode === 'single'
          ? `문항 ${state.currentQIndex + 1} / ${QUESTIONS.length}`
          : `전체 문항 (${QUESTIONS.length}문항)`;
      document.getElementById('quiz-answered-badge').textContent = `${answeredCount} / ${QUESTIONS.length} 완료`;
      document.getElementById('quiz-progress-bar').style.width = `${Math.max(6.66, pct)}%`;
    }

    function renderSingleQuestion() {
      const q = QUESTIONS[state.currentQIndex];
      const currentAns = state.answers[q.id];

      document.getElementById('single-q-num').textContent = `Q${state.currentQIndex + 1}`;
      document.getElementById('single-q-text').textContent = q.text;

      const optionsBox = document.getElementById('single-q-options');
      optionsBox.innerHTML = STAR_LABELS.map(opt => {
        const selected = currentAns === opt.score;
        return `
          <button data-score="${opt.score}" class="star-btn flex flex-row items-center justify-between gap-2 rounded-2xl border-2 px-4 py-3.5 text-left sm:flex-col sm:justify-center sm:text-center ${
            selected
              ? 'border-amber-400 bg-amber-50 text-amber-900 shadow-sm'
              : 'border-slate-200 bg-white text-slate-700 hover:border-teal-300 hover:bg-teal-50/40'
          }">
            <span class="text-base font-bold tracking-widest text-amber-500 sm:text-lg">${opt.stars}</span>
            <span class="text-xs font-bold sm:text-sm">${opt.label}</span>
          </button>
        `;
      }).join('');

      optionsBox.querySelectorAll('.star-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const score = Number(btn.dataset.score);
          state.answers[q.id] = score;
          document.getElementById('quiz-error-msg').classList.add('hidden');
          updateQuizProgress();
          renderSingleQuestion();

          // Auto-advance smoothly if not last question
          if (state.currentQIndex < QUESTIONS.length - 1) {
            setTimeout(() => {
              state.currentQIndex++;
              renderSingleQuestion();
              updateQuizProgress();
            }, 220);
          }
        });
      });

      const prevBtn = document.getElementById('prev-q-btn');
      const nextBtn = document.getElementById('next-q-btn');
      const submitBtn = document.getElementById('submit-quiz-btn');

      prevBtn.disabled = state.currentQIndex === 0;
      const isLast = state.currentQIndex === QUESTIONS.length - 1;
      nextBtn.classList.toggle('hidden', isLast);
      submitBtn.classList.toggle('hidden', !isLast);

      updateQuizProgress();
    }

    function renderAllQuestions() {
      const list = document.getElementById('all-questions-list');
      list.innerHTML = QUESTIONS.map((q, idx) => {
        const ans = state.answers[q.id];
        return `
          <div class="flex flex-col gap-3 p-4 sm:flex-row sm:items-center sm:justify-between">
            <div class="flex-1 text-sm font-semibold text-slate-800">
              <span class="mr-1.5 inline-block rounded bg-teal-100 px-1.5 py-0.5 text-xs font-bold text-teal-800">${idx + 1}</span>
              ${q.text}
            </div>
            <div class="grid grid-cols-4 gap-1.5 shrink-0">
              ${STAR_LABELS.map(opt => {
                const selected = ans === opt.score;
                return `
                  <button data-qid="${q.id}" data-score="${opt.score}" class="all-star-btn rounded-xl border px-2 py-2 text-center transition ${
                    selected
                      ? 'border-amber-400 bg-amber-50 text-amber-900 font-bold'
                      : 'border-slate-200 bg-slate-50 text-slate-600 hover:border-teal-300'
                  }">
                    <div class="text-xs text-amber-500">${'★'.repeat(opt.score)}</div>
                    <div class="text-[10px] mt-0.5">${opt.label}</div>
                  </button>
                `;
              }).join('')}
            </div>
          </div>
        `;
      }).join('');

      list.querySelectorAll('.all-star-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const qid = Number(btn.dataset.qid);
          const score = Number(btn.dataset.score);
          state.answers[qid] = score;
          document.getElementById('quiz-error-msg').classList.add('hidden');
          renderAllQuestions();
          updateQuizProgress();
        });
      });
      updateQuizProgress();
    }

    function toggleQuizViewMode() {
      state.quizViewMode = state.quizViewMode === 'single' ? 'all' : 'single';
      const singleBox = document.getElementById('single-question-container');
      const allBox = document.getElementById('all-questions-container');
      const btn = document.getElementById('toggle-view-mode-btn');

      if (state.quizViewMode === 'all') {
        singleBox.classList.add('hidden');
        allBox.classList.remove('hidden');
        btn.textContent = '한 문항씩 보기';
        renderAllQuestions();
      } else {
        allBox.classList.add('hidden');
        singleBox.classList.remove('hidden');
        btn.textContent = '전체 문항 한눈에 보기';
        renderSingleQuestion();
      }
    }

    function submitQuiz() {
      const missing = QUESTIONS.filter(q => !state.answers[q.id]);
      const errEl = document.getElementById('quiz-error-msg');
      if (missing.length > 0) {
        errEl.textContent = `아직 답하지 않은 문항이 ${missing.length}개 있어요! (${missing.map(m => m.id + '번').join(', ')})`;
        errEl.classList.remove('hidden');
        if (state.quizViewMode === 'single') {
          state.currentQIndex = QUESTIONS.findIndex(q => q.id === missing[0].id);
          renderSingleQuestion();
        }
        return;
      }
      errEl.classList.add('hidden');

      // Calculate raw & max possible weighted score per type
      const rawScores = {};
      const maxScores = {};
      TYPE_KEYS.forEach(k => { rawScores[k] = 0; maxScores[k] = 0; });

      QUESTIONS.forEach(q => {
        const val = state.answers[q.id];
        Object.entries(q.weights).forEach(([typeKey, weight]) => {
          rawScores[typeKey] += val * weight;
          maxScores[typeKey] += 4 * weight;
        });
      });

      // Normalize to 0-100 scale
      const normalized = {};
      TYPE_KEYS.forEach(k => {
        normalized[k] = maxScores[k] > 0 ? Math.round((rawScores[k] / maxScores[k]) * 100) : 0;
      });

      const sortedTypes = [...TYPE_KEYS].sort((a, b) => normalized[b] - normalized[a]);
      const primaryType = sortedTypes[0];
      const secondaryType = sortedTypes[1];
      const displayName = state.studentName.trim() || '익명 학생';

      state.lastResult = {
        name: displayName,
        primaryType,
        secondaryType,
        normalizedScores: normalized
      };

      // Save to class records (replace sample mode if user starts real recording or append if already live)
      if (state.isSampleData) {
        state.classRecords = [{ name: displayName, type: primaryType }];
        state.isSampleData = false;
      } else {
        state.classRecords.push({ name: displayName, type: primaryType });
      }
      saveClassRecords();

      renderResultView();
      showView('result');

      if (typeof confetti === 'function') {
        try {
          confetti({ particleCount: 70, spread: 65, origin: { y: 0.65 } });
        } catch (e) {}
      }
    }

    // ==========================================
    // 7. Result View & Chart
    // ==========================================
    function renderResultView() {
      const res = state.lastResult;
      if (!res) return;
      const t = CONSUMER_TYPES[res.primaryType];
      const sec = CONSUMER_TYPES[res.secondaryType];

      document.getElementById('result-avatar-box').innerHTML = t.svg;
      document.getElementById('result-avatar-box').className = `flex h-40 w-40 shrink-0 items-center justify-center rounded-3xl p-4 shadow-inner sm:h-48 sm:w-48 ${t.bgSoft}`;
      document.getElementById('result-student-badge').textContent = `${res.name}님의 결과`;
      const codeBadge = document.getElementById('result-mbti-code');
      codeBadge.textContent = t.mbtiCode;
      codeBadge.className = `rounded-full px-3 py-1 text-xs font-extrabold tracking-wider ${t.badgeClass}`;

      document.getElementById('result-blank-fill').textContent = t.name;
      document.getElementById('result-type-title').textContent = t.name;
      const tagEl = document.getElementById('result-tagline');
      tagEl.textContent = t.tagline;
      tagEl.className = `text-sm font-bold sm:text-base ${t.textStrong}`;

      document.getElementById('result-hashtags').innerHTML = t.hashtags
        .map(tag => `<span class="rounded-full bg-slate-100 px-3 py-1 text-xs font-semibold text-slate-700">${tag}</span>`)
        .join('');

      document.getElementById('result-description').textContent = t.description;
      document.getElementById('result-strength').textContent = t.strength;
      document.getElementById('result-tip').textContent = t.tip;
      document.getElementById('result-secondary-badge').textContent = `2순위 부캐 성향: ${sec.name}`;

      // Render Chart.js horizontal bar chart
      const ctx = document.getElementById('my-scores-chart').getContext('2d');
      if (state.myChart) state.myChart.destroy();

      const labels = TYPE_KEYS.map(k => CONSUMER_TYPES[k].name);
      const dataVals = TYPE_KEYS.map(k => res.normalizedScores[k]);
      const bgColors = TYPE_KEYS.map(k => CONSUMER_TYPES[k].color);

      state.myChart = new Chart(ctx, {
        type: 'bar',
        data: {
          labels,
          datasets: [{
            label: '성향 지수 (%)',
            data: dataVals,
            backgroundColor: bgColors,
            borderRadius: 8,
            barThickness: 22
          }]
        },
        options: {
          indexAxis: 'y',
          responsive: true,
          maintainAspectRatio: false,
          onClick: (_, elements) => {
            if (elements.length > 0) {
              const idx = elements[0].index;
              openTypeModal(TYPE_KEYS[idx]);
            }
          },
          plugins: {
            legend: { display: false },
            tooltip: {
              callbacks: {
                label: ctx => ` ${ctx.raw}%`
              }
            }
          },
          scales: {
            x: { min: 0, max: 100, grid: { color: '#f1f5f9' } },
            y: { grid: { display: false }, ticks: { font: { weight: 'bold' } } }
          }
        }
      });
    }

    // ==========================================
    // 8. Class Dashboard ("우리 학급의 소비 유형")
    // ==========================================
    function renderClassDashboard() {
      const total = state.classRecords.length;
      document.getElementById('class-total-count').textContent = `${total}명`;

      const statusText = document.getElementById('class-data-status-text');
      if (state.isSampleData) {
        statusText.innerHTML = '현재 <strong>예시 학급 데이터(28명)</strong>를 미리 보고 있어요. 실제 학생이 체크리스트를 완료하면 우리 반 데이터로 자동 전환됩니다.';
      } else {
        statusText.innerHTML = `현재 <strong>실제 참여 기록(${total}명)</strong>이 반영되어 있습니다. (같은 기기 연속 참여 + 코드 합산)`;
      }

      // Count by type
      const counts = {};
      TYPE_KEYS.forEach(k => { counts[k] = 0; });
      state.classRecords.forEach(r => {
        if (counts[r.type] !== undefined) counts[r.type]++;
      });

      // Sort descending by count
      const ranked = [...TYPE_KEYS].sort((a, b) => counts[b] - counts[a]);

      // Render Class Chart
      const ctx = document.getElementById('class-ranking-chart').getContext('2d');
      if (state.classChart) state.classChart.destroy();

      state.classChart = new Chart(ctx, {
        type: 'bar',
        data: {
          labels: ranked.map(k => CONSUMER_TYPES[k].name),
          datasets: [{
            label: '학생 수 (명)',
            data: ranked.map(k => counts[k]),
            backgroundColor: ranked.map(k => CONSUMER_TYPES[k].color),
            borderRadius: 10,
            barThickness: 32
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          onClick: (_, elements) => {
            if (elements.length > 0) {
              const typeKey = ranked[elements[0].index];
              openTypeModal(typeKey, `학급 ${elements[0].index + 1}위`);
            }
          },
          plugins: {
            legend: { display: false },
            tooltip: {
              callbacks: {
                label: ctx => {
                  const pct = total > 0 ? Math.round((ctx.raw / total) * 100) : 0;
                  return ` ${ctx.raw}명 (${pct}%)`;
                }
              }
            }
          },
          scales: {
            y: { beginAtZero: true, ticks: { stepSize: 1 }, grid: { color: '#f1f5f9' } },
            x: { grid: { display: false }, ticks: { font: { weight: 'bold' } } }
          }
        }
      });

      // Render Ranked Cards (1st to 6th)
      const listEl = document.getElementById('class-ranking-list');
      listEl.innerHTML = ranked.map((k, idx) => {
        const t = CONSUMER_TYPES[k];
        const count = counts[k];
        const pct = total > 0 ? Math.round((count / total) * 100) : 0;
        const rankNum = idx + 1;
        const medal = rankNum === 1 ? '🥇 1위' : rankNum === 2 ? '🥈 2위' : rankNum === 3 ? '🥉 3위' : `${rankNum}위`;
        const isMine = state.lastResult && state.lastResult.primaryType === k;

        return `
          <button data-type-id="${k}" data-rank="${medal}" class="rank-card type-pill flex items-center justify-between gap-3 rounded-2xl border ${isMine ? 'border-teal-500 ring-2 ring-teal-200' : t.borderSoft} bg-white p-4 text-left">
            <div class="flex items-center gap-3 min-w-0">
              <div class="h-14 w-14 shrink-0">${t.svg}</div>
              <div class="min-w-0">
                <div class="flex flex-wrap items-center gap-1.5">
                  <span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs font-extrabold text-slate-800">${medal}</span>
                  ${isMine ? '<span class="rounded-md bg-teal-600 px-2 py-0.5 text-[11px] font-bold text-white">내 유형</span>' : ''}
                </div>
                <h4 class="mt-1 text-base font-extrabold text-slate-900 truncate">${t.name}</h4>
                <p class="text-xs text-slate-500 truncate">${t.tagline}</p>
              </div>
            </div>
            <div class="text-right shrink-0">
              <p class="text-lg font-extrabold ${t.textStrong}">${count}명</p>
              <p class="text-xs font-semibold text-slate-500">${pct}%</p>
              <span class="mt-1 inline-block text-[11px] font-bold text-teal-600">설명 보기 →</span>
            </div>
          </button>
        `;
      }).join('');

      listEl.querySelectorAll('.rank-card').forEach(btn => {
        btn.addEventListener('click', () => openTypeModal(btn.dataset.typeId, btn.dataset.rank));
      });
    }

    // ==========================================
    // 9. QR Code Generation
    // ==========================================
    function isLocalOrSandboxUrl(url) {
      return !url || !url.startsWith('http') || url.includes('usercontent') || url.includes('localhost') || url.includes('127.0.0.1') || url.includes('example.com');
    }

    function renderQRCode(targetUrl) {
      const container = document.getElementById('qr-code-display');
      const urlPreview = document.getElementById('qr-url-preview');
      const warningBox = document.getElementById('qr-preview-warning');
      let cleanUrl = (targetUrl || window.location.href).trim();
      if (cleanUrl && !/^https?:\/\//i.test(cleanUrl) && cleanUrl.includes('.')) {
        cleanUrl = 'https://' + cleanUrl;
      }

      urlPreview.textContent = cleanUrl;
      urlPreview.href = /^https?:\/\//i.test(cleanUrl) ? cleanUrl : '#';
      warningBox.classList.toggle('hidden', !isLocalOrSandboxUrl(cleanUrl));

      container.innerHTML = '';
      if (typeof qrcode === 'function') {
        try {
          if (qrcode.stringToBytesFuncs && qrcode.stringToBytesFuncs['UTF-8']) {
            qrcode.stringToBytes = qrcode.stringToBytesFuncs['UTF-8'];
          }
          const qr = qrcode(0, 'M');
          qr.addData(cleanUrl);
          qr.make();
          container.innerHTML = qr.createSvgTag({ cellSize: 5, margin: 2 });
          const svgEl = container.querySelector('svg');
          if (svgEl) {
            svgEl.setAttribute('class', 'h-44 w-44');
          }
          return;
        } catch (e) {}
      }
      container.innerHTML = '<p class="text-xs text-slate-500 p-4">URL이 너무 길거나 QR 생성기를 불러올 수 없습니다. 짧은 배포 링크를 입력해 주세요.</p>';
    }

    function openQRModal() {
      const input = document.getElementById('qr-custom-url');
      if (!input.value) {
        const current = window.location.href;
        input.value = current.startsWith('http') ? current : '';
      }
      renderQRCode(input.value || window.location.href);
      const modal = document.getElementById('qr-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeQRModal() {
      const modal = document.getElementById('qr-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function downloadQR() {
      const svgEl = document.querySelector('#qr-code-display svg');
      if (!svgEl) {
        showToast('저장할 QR코드가 없습니다.');
        return;
      }
      const serializer = new XMLSerializer();
      const svgStr = serializer.serializeToString(svgEl);
      const blob = new Blob([svgStr], { type: 'image/svg+xml;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = '소비유형_체크리스트_QR코드.svg';
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('QR코드 이미지가 저장되었습니다!');
    }

    // ==========================================
    // 10. Event Listeners & Init
    // ==========================================
    document.addEventListener('DOMContentLoaded', () => {
      loadClassRecords();
      loadCustomConfig();
      renderIntroTypes();
      if (typeof lucide !== 'undefined') lucide.createIcons();

      // Navigation
      document.getElementById('nav-home-btn').addEventListener('click', () => showView('intro'));
      document.getElementById('nav-quiz-btn').addEventListener('click', () => {
        showView(state.lastResult && Object.keys(state.answers).length === QUESTIONS.length ? 'result' : 'intro');
      });
      document.getElementById('nav-class-btn').addEventListener('click', () => showView('class'));
      document.getElementById('nav-qr-btn').addEventListener('click', openQRModal);

      // Intro Start
      document.getElementById('start-quiz-btn').addEventListener('click', () => {
        state.studentName = document.getElementById('student-name-input').value.trim();
        state.currentQIndex = 0;
        renderSingleQuestion();
        showView('quiz');
      });

      // Quiz Controls
      document.getElementById('toggle-view-mode-btn').addEventListener('click', toggleQuizViewMode);
      document.getElementById('prev-q-btn').addEventListener('click', () => {
        if (state.currentQIndex > 0) {
          state.currentQIndex--;
          renderSingleQuestion();
        }
      });
      document.getElementById('next-q-btn').addEventListener('click', () => {
        const q = QUESTIONS[state.currentQIndex];
        const errEl = document.getElementById('quiz-error-msg');
        if (!state.answers[q.id]) {
          errEl.textContent = '별점을 선택해야 다음 문항으로 넘어갈 수 있어요!';
          errEl.classList.remove('hidden');
          return;
        }
        errEl.classList.add('hidden');
        if (state.currentQIndex < QUESTIONS.length - 1) {
          state.currentQIndex++;
          renderSingleQuestion();
        }
      });
      document.getElementById('submit-quiz-btn').addEventListener('click', submitQuiz);
      document.getElementById('submit-all-btn').addEventListener('click', submitQuiz);

      // Result Controls
      document.getElementById('goto-class-btn').addEventListener('click', () => showView('class'));
      document.getElementById('retake-btn').addEventListener('click', () => {
        state.answers = {};
        state.currentQIndex = 0;
        state.lastResult = null;
        document.getElementById('student-name-input').value = '';
        showView('intro');
      });
      document.getElementById('copy-share-code-btn').addEventListener('click', () => {
        if (!state.lastResult) return;
        const code = `${state.lastResult.name}:${state.lastResult.primaryType}`;
        if (navigator.clipboard && navigator.clipboard.writeText) {
          navigator.clipboard.writeText(code).then(() => showToast(`결과 코드 복사 완료! (${code})`)).catch(() => fallbackCopy(code));
        } else {
          fallbackCopy(code);
        }
      });

      function fallbackCopy(text) {
        const ta = document.createElement('textarea');
        ta.value = text;
        document.body.appendChild(ta);
        ta.select();
        try {
          document.execCommand('copy');
          showToast(`결과 코드 복사 완료! (${text})`);
        } catch (e) {
          showToast(`코드: ${text}`);
        }
        document.body.removeChild(ta);
      }

      // Class Controls
      document.getElementById('load-sample-btn').addEventListener('click', () => {
        state.classRecords = [...SAMPLE_CLASS_DATA];
        state.isSampleData = true;
        saveClassRecords();
        renderClassDashboard();
        showToast('예시 학급 데이터(28명)를 불러왔습니다.');
      });
      document.getElementById('reset-class-btn').addEventListener('click', () => {
        state.classRecords = [];
        state.isSampleData = false;
        saveClassRecords();
        renderClassDashboard();
        showToast('학급 참여 기록이 초기화되었습니다.');
      });

      // Import Modal
      const importModal = document.getElementById('import-modal');
      document.getElementById('open-import-modal-btn').addEventListener('click', () => {
        document.getElementById('import-feedback').classList.add('hidden');
        importModal.classList.remove('hidden');
        importModal.classList.add('flex');
      });
      const closeImport = () => {
        importModal.classList.add('hidden');
        importModal.classList.remove('flex');
      };
      document.getElementById('close-import-modal-btn').addEventListener('click', closeImport);
      document.getElementById('import-cancel-btn').addEventListener('click', closeImport);
      document.getElementById('import-apply-btn').addEventListener('click', () => {
        const lines = document.getElementById('import-textarea').value.split('\n').map(l => l.trim()).filter(Boolean);
        const valid = [];
        lines.forEach(line => {
          const parts = line.split(':');
          const typeKey = parts[parts.length - 1].trim();
          const name = parts.length > 1 ? parts.slice(0, -1).join(':').trim() : '학생';
          if (CONSUMER_TYPES[typeKey]) {
            valid.push({ name: name || '학생', type: typeKey });
          }
        });

        const fb = document.getElementById('import-feedback');
        if (valid.length === 0) {
          fb.textContent = '올바른 결과 코드를 찾지 못했어요. (예: 김민준:value)';
          fb.className = 'text-xs font-semibold text-rose-600';
          fb.classList.remove('hidden');
          return;
        }
        if (state.isSampleData) {
          state.classRecords = [...valid];
          state.isSampleData = false;
        } else {
          state.classRecords.push(...valid);
        }
        saveClassRecords();
        document.getElementById('import-textarea').value = '';
        closeImport();
        renderClassDashboard();
        showToast(`${valid.length}명의 결과가 학급 순위에 합산되었습니다!`);
      });

      // Type Modal Close
      document.getElementById('close-type-modal-btn').addEventListener('click', closeTypeModal);
      document.getElementById('type-detail-modal').addEventListener('click', e => {
        if (e.target.id === 'type-detail-modal') closeTypeModal();
      });

      // QR Modal Controls
      document.getElementById('close-qr-modal-btn').addEventListener('click', closeQRModal);
      document.getElementById('qr-close-footer-btn').addEventListener('click', closeQRModal);
      const applyCustomQr = () => {
        const val = document.getElementById('qr-custom-url').value.trim();
        if (!val) {
          showToast('배포된 웹 주소(https://...)를 입력해 주세요.');
          return;
        }
        renderQRCode(val);
        showToast('QR코드가 새 주소로 업데이트되었습니다.');
      };
      document.getElementById('qr-update-btn').addEventListener('click', applyCustomQr);
      document.getElementById('qr-custom-url').addEventListener('keydown', e => {
        if (e.key === 'Enter') {
          e.preventDefault();
          applyCustomQr();
        }
      });
      document.getElementById('qr-download-btn').addEventListener('click', downloadQR);
      document.getElementById('html-download-btn').addEventListener('click', exportConfiguredHtml);

      // ==========================================
      // 11. Page Detail Editor Logic
      // ==========================================
      const editorModal = document.getElementById('editor-modal');

      function populateEditorFields() {
        document.getElementById('edit-subtitle').value = appMeta.subtitle;
        document.getElementById('edit-title').value = appMeta.title;
        document.getElementById('edit-desc').value = appMeta.desc;
        STAR_LABELS.forEach((s, idx) => {
          document.getElementById(`edit-star-${idx + 1}`).value = s.label;
        });

        const qList = document.getElementById('editor-questions-list');
        qList.innerHTML = QUESTIONS.map((q, idx) => `
          <div class="flex items-center gap-2">
            <span class="w-7 shrink-0 text-center text-xs font-extrabold text-teal-700">Q${idx + 1}</span>
            <input data-eq-idx="${idx}" type="text" value="${q.text.replace(/"/g, '&quot;')}"
              class="editor-q-input flex-1 rounded-xl border border-slate-300 px-3 py-2 text-xs text-slate-800 focus:border-teal-500 focus:outline-none" />
          </div>
        `).join('');

        const tList = document.getElementById('editor-types-list');
        tList.innerHTML = TYPE_KEYS.map(k => {
          const t = CONSUMER_TYPES[k];
          return `
            <div class="rounded-2xl border ${t.borderSoft} ${t.bgSoft} p-4 space-y-2.5">
              <div class="flex items-center gap-2">
                <span class="rounded-full px-2.5 py-0.5 text-[11px] font-extrabold ${t.badgeClass}">${t.mbtiCode}</span>
                <input data-et-key="${k}" data-et-field="name" type="text" value="${t.name.replace(/"/g, '&quot;')}"
                  class="editor-t-input flex-1 rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs font-bold text-slate-900" placeholder="유형 이름" />
              </div>
              <input data-et-key="${k}" data-et-field="tagline" type="text" value="${t.tagline.replace(/"/g, '&quot;')}"
                class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 줄 소개" />
              <textarea data-et-key="${k}" data-et-field="description" rows="2"
                class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="소비 스타일 설명">${t.description}</textarea>
              <div class="grid gap-2 sm:grid-cols-2">
                <textarea data-et-key="${k}" data-et-field="strength" rows="2"
                  class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="멋진 강점">${t.strength}</textarea>
                <textarea data-et-key="${k}" data-et-field="tip" rows="2"
                  class="editor-t-input w-full rounded-lg border border-slate-300 bg-white px-2.5 py-1.5 text-xs text-slate-800" placeholder="한 걸음 팁">${t.tip}</textarea>
              </div>
            </div>
          `;
        }).join('');
      }

      function saveEditorChanges() {
        const newCfg = {
          meta: {
            subtitle: document.getElementById('edit-subtitle').value.trim() || DEFAULT_META.subtitle,
            title: document.getElementById('edit-title').value.trim() || DEFAULT_META.title,
            desc: document.getElementById('edit-desc').value.trim() || DEFAULT_META.desc
          },
          starLabels: [1, 2, 3, 4].map(i => document.getElementById(`edit-star-${i}`).value.trim() || DEFAULT_STAR_LABELS[i - 1]),
          questions: Array.from(document.querySelectorAll('.editor-q-input')).map((el, idx) => el.value.trim() || DEFAULT_QUESTIONS[idx]),
          types: {}
        };
        TYPE_KEYS.forEach(k => { newCfg.types[k] = {}; });
        document.querySelectorAll('.editor-t-input').forEach(el => {
          const k = el.dataset.etKey;
          const field = el.dataset.etField;
          newCfg.types[k][field] = el.value.trim() || DEFAULT_TYPES[k][field];
        });

        applyConfigObject(newCfg);
        try {
          localStorage.setItem(CONFIG_STORAGE_KEY, JSON.stringify(newCfg));
        } catch (e) {}
        editorModal.classList.add('hidden');
        editorModal.classList.remove('flex');
        showToast('수정 사항이 저장되어 페이지에 바로 적용되었습니다!');
      }

      document.getElementById('nav-edit-btn').addEventListener('click', () => {
        populateEditorFields();
        editorModal.classList.remove('hidden');
        editorModal.classList.add('flex');
      });
      document.getElementById('close-editor-modal-btn').addEventListener('click', () => {
        editorModal.classList.add('hidden');
        editorModal.classList.remove('flex');
      });
      editorModal.addEventListener('click', e => {
        if (e.target.id === 'editor-modal') {
          editorModal.classList.add('hidden');
          editorModal.classList.remove('flex');
        }
      });

      document.querySelectorAll('.editor-tab').forEach(btn => {
        btn.addEventListener('click', () => {
          const target = btn.dataset.etab;
          document.querySelectorAll('.editor-tab').forEach(b => {
            const active = b.dataset.etab === target;
            b.className = active
              ? 'editor-tab rounded-xl bg-teal-600 px-3.5 py-1.5 text-xs font-bold text-white'
              : 'editor-tab rounded-xl bg-white px-3.5 py-1.5 text-xs font-bold text-slate-600 border border-slate-200';
          });
          ['general', 'questions', 'types'].forEach(t => {
            document.getElementById(`etab-${t}`).classList.toggle('hidden', t !== target);
          });
        });
      });

      document.getElementById('editor-save-btn').addEventListener('click', saveEditorChanges);
      document.getElementById('editor-export-html-btn').addEventListener('click', () => {
        saveEditorChanges();
        exportConfiguredHtml();
      });
      document.getElementById('editor-reset-btn').addEventListener('click', () => {
        const defaultCfg = {
          meta: { ...DEFAULT_META },
          starLabels: [...DEFAULT_STAR_LABELS],
          questions: [...DEFAULT_QUESTIONS],
          types: JSON.parse(JSON.stringify(DEFAULT_TYPES))
        };
        applyConfigObject(defaultCfg);
        try { localStorage.removeItem(CONFIG_STORAGE_KEY); } catch (e) {}
        populateEditorFields();
        showToast('모든 문구와 문항이 기본값으로 초기화되었습니다.');
      });
      document.getElementById('qr-modal').addEventListener('click', e => {
        if (e.target.id === 'qr-modal') closeQRModal();
      });
    });
  </script>

</body></html>
