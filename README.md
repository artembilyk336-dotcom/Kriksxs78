[Test_UkrLit_8klas_Prosto (2).html](https://github.com/user-attachments/files/36454214/Test_UkrLit_8klas_Prosto.2.html)
<!DOCTYPE html>
<html lang="uk"><head><script data-bard-client-injected="true">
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

}))({"textModelName":"gemini-3.5-flash-lite","imageModelName":"imagen-4.0-generate-001","imageEditModelName":"gemini-3.1-flash-image","imageTransformModelName":"gemini-3-pro-image","videoModelName":"veo-2.0-generate-001","ttsModelName":"gemini-2.5-flash-preview-tts","deprecatedTextModelNames":["gemini-2.0-flash","gemini-2.5-flash","gemini-2.5-flash-preview-04-17","gemini-2.5-flash-preview-05-20","gemini-2.5-flash-preview-09-2025","gemini-3-flash-preview","gemini-3.8-flash"],"deprecatedImageModelNames":["imagen-3.0-generate-001","imagen-3.0-generate-002"],"deprecatedGenerateImageModelNames":["gemini-2.5-flash-image-preview","gemini-2.5-flash-image","gemini-3.1-flash-image-preview"],"deprecatedImageTransformModelNames":["gemini-3-pro-image-preview-11-2025"]})</script><script data-bard-client-injected="true">(function() {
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
  <title>Тест-тренажер: Українська література (8 клас)</title>
  <!-- Підключення Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Підключення шрифту Inter та іконок Font Awesome -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin="">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&amp;display=swap" rel="stylesheet">
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
  <style>
    body {
      font-family: 'Inter', sans-serif;
      background-color: #f3f6fb;
      color: #1e293b;
    }
    /* Плавні переходи для карток відповідей */
    .option-card {
      transition: all 0.2s cubic-bezier(0.4, 0, 0.2, 1);
    }
    .option-card:hover:not(:disabled) {
      transform: translateY(-2px);
      box-shadow: 0 8px 20px -4px rgba(59, 130, 246, 0.15);
    }
    /* Кастомний скролбар */
    ::-webkit-scrollbar {
      width: 8px;
      height: 8px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
  </style>
<style>*, ::before, ::after{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }::backdrop{--tw-border-spacing-x:0;--tw-border-spacing-y:0;--tw-translate-x:0;--tw-translate-y:0;--tw-rotate:0;--tw-skew-x:0;--tw-skew-y:0;--tw-scale-x:1;--tw-scale-y:1;--tw-pan-x: ;--tw-pan-y: ;--tw-pinch-zoom: ;--tw-scroll-snap-strictness:proximity;--tw-gradient-from-position: ;--tw-gradient-via-position: ;--tw-gradient-to-position: ;--tw-ordinal: ;--tw-slashed-zero: ;--tw-numeric-figure: ;--tw-numeric-spacing: ;--tw-numeric-fraction: ;--tw-ring-inset: ;--tw-ring-offset-width:0px;--tw-ring-offset-color:#fff;--tw-ring-color:rgb(59 130 246 / 0.5);--tw-ring-offset-shadow:0 0 #0000;--tw-ring-shadow:0 0 #0000;--tw-shadow:0 0 #0000;--tw-shadow-colored:0 0 #0000;--tw-blur: ;--tw-brightness: ;--tw-contrast: ;--tw-grayscale: ;--tw-hue-rotate: ;--tw-invert: ;--tw-saturate: ;--tw-sepia: ;--tw-drop-shadow: ;--tw-backdrop-blur: ;--tw-backdrop-brightness: ;--tw-backdrop-contrast: ;--tw-backdrop-grayscale: ;--tw-backdrop-hue-rotate: ;--tw-backdrop-invert: ;--tw-backdrop-opacity: ;--tw-backdrop-saturate: ;--tw-backdrop-sepia: ;--tw-contain-size: ;--tw-contain-layout: ;--tw-contain-paint: ;--tw-contain-style: }/* ! tailwindcss v3.4.17 | MIT License | https://tailwindcss.com */*,::after,::before{box-sizing:border-box;border-width:0;border-style:solid;border-color:#e5e7eb}::after,::before{--tw-content:''}:host,html{line-height:1.5;-webkit-text-size-adjust:100%;-moz-tab-size:4;tab-size:4;font-family:ui-sans-serif, system-ui, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";font-feature-settings:normal;font-variation-settings:normal;-webkit-tap-highlight-color:transparent}body{margin:0;line-height:inherit}hr{height:0;color:inherit;border-top-width:1px}abbr:where([title]){-webkit-text-decoration:underline dotted;text-decoration:underline dotted}h1,h2,h3,h4,h5,h6{font-size:inherit;font-weight:inherit}a{color:inherit;text-decoration:inherit}b,strong{font-weight:bolder}code,kbd,pre,samp{font-family:ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;font-feature-settings:normal;font-variation-settings:normal;font-size:1em}small{font-size:80%}sub,sup{font-size:75%;line-height:0;position:relative;vertical-align:baseline}sub{bottom:-.25em}sup{top:-.5em}table{text-indent:0;border-color:inherit;border-collapse:collapse}button,input,optgroup,select,textarea{font-family:inherit;font-feature-settings:inherit;font-variation-settings:inherit;font-size:100%;font-weight:inherit;line-height:inherit;letter-spacing:inherit;color:inherit;margin:0;padding:0}button,select{text-transform:none}button,input:where([type=button]),input:where([type=reset]),input:where([type=submit]){-webkit-appearance:button;background-color:transparent;background-image:none}:-moz-focusring{outline:auto}:-moz-ui-invalid{box-shadow:none}progress{vertical-align:baseline}::-webkit-inner-spin-button,::-webkit-outer-spin-button{height:auto}[type=search]{-webkit-appearance:textfield;outline-offset:-2px}::-webkit-search-decoration{-webkit-appearance:none}::-webkit-file-upload-button{-webkit-appearance:button;font:inherit}summary{display:list-item}blockquote,dd,dl,figure,h1,h2,h3,h4,h5,h6,hr,p,pre{margin:0}fieldset{margin:0;padding:0}legend{padding:0}menu,ol,ul{list-style:none;margin:0;padding:0}dialog{padding:0}textarea{resize:vertical}input::placeholder,textarea::placeholder{opacity:1;color:#9ca3af}[role=button],button{cursor:pointer}:disabled{cursor:default}audio,canvas,embed,iframe,img,object,svg,video{display:block;vertical-align:middle}img,video{max-width:100%;height:auto}[hidden]:where(:not([hidden=until-found])){display:none}.pointer-events-none{pointer-events:none}.fixed{position:fixed}.relative{position:relative}.sticky{position:sticky}.bottom-5{bottom:1.25rem}.right-5{right:1.25rem}.top-0{top:0px}.z-30{z-index:30}.z-50{z-index:50}.mx-auto{margin-left:auto;margin-right:auto}.mb-1{margin-bottom:0.25rem}.mb-1\.5{margin-bottom:0.375rem}.mb-2{margin-bottom:0.5rem}.mb-3{margin-bottom:0.75rem}.mb-4{margin-bottom:1rem}.mb-5{margin-bottom:1.25rem}.mb-6{margin-bottom:1.5rem}.mb-7{margin-bottom:1.75rem}.mb-8{margin-bottom:2rem}.mr-1{margin-right:0.25rem}.mt-0\.5{margin-top:0.125rem}.mt-6{margin-top:1.5rem}.mt-8{margin-top:2rem}.block{display:block}.inline-block{display:inline-block}.flex{display:flex}.inline-flex{display:inline-flex}.grid{display:grid}.hidden{display:none}.h-10{height:2.5rem}.h-16{height:4rem}.h-2{height:0.5rem}.h-20{height:5rem}.h-5{height:1.25rem}.h-full{height:100%}.min-h-screen{min-height:100vh}.w-10{width:2.5rem}.w-16{width:4rem}.w-20{width:5rem}.w-5{width:1.25rem}.w-full{width:100%}.max-w-2xl{max-width:42rem}.max-w-4xl{max-width:56rem}.max-w-xl{max-width:36rem}.flex-grow{flex-grow:1}.translate-y-24{--tw-translate-y:6rem;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.transform{transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.cursor-pointer{cursor:pointer}.select-none{-webkit-user-select:none;user-select:none}.grid-cols-1{grid-template-columns:repeat(1, minmax(0, 1fr))}.grid-cols-3{grid-template-columns:repeat(3, minmax(0, 1fr))}.flex-col{flex-direction:column}.flex-wrap{flex-wrap:wrap}.items-start{align-items:flex-start}.items-center{align-items:center}.justify-center{justify-content:center}.justify-between{justify-content:space-between}.gap-1{gap:0.25rem}.gap-1\.5{gap:0.375rem}.gap-2{gap:0.5rem}.gap-2\.5{gap:0.625rem}.gap-3{gap:0.75rem}.gap-4{gap:1rem}.space-y-3 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(0.75rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(0.75rem * var(--tw-space-y-reverse))}.space-y-4 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1rem * var(--tw-space-y-reverse))}.space-y-5 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.25rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.25rem * var(--tw-space-y-reverse))}.space-y-6 > :not([hidden]) ~ :not([hidden]){--tw-space-y-reverse:0;margin-top:calc(1.5rem * calc(1 - var(--tw-space-y-reverse)));margin-bottom:calc(1.5rem * var(--tw-space-y-reverse))}.overflow-hidden{overflow:hidden}.rounded{border-radius:0.25rem}.rounded-2xl{border-radius:1rem}.rounded-3xl{border-radius:1.5rem}.rounded-full{border-radius:9999px}.rounded-lg{border-radius:0.5rem}.rounded-md{border-radius:0.375rem}.rounded-xl{border-radius:0.75rem}.border{border-width:1px}.border-2{border-width:2px}.border-b{border-bottom-width:1px}.border-t{border-top-width:1px}.border-amber-100{--tw-border-opacity:1;border-color:rgb(254 243 199 / var(--tw-border-opacity, 1))}.border-amber-200{--tw-border-opacity:1;border-color:rgb(253 230 138 / var(--tw-border-opacity, 1))}.border-blue-100{--tw-border-opacity:1;border-color:rgb(219 234 254 / var(--tw-border-opacity, 1))}.border-blue-600{--tw-border-opacity:1;border-color:rgb(37 99 235 / var(--tw-border-opacity, 1))}.border-emerald-100{--tw-border-opacity:1;border-color:rgb(209 250 229 / var(--tw-border-opacity, 1))}.border-emerald-200{--tw-border-opacity:1;border-color:rgb(167 243 208 / var(--tw-border-opacity, 1))}.border-slate-100{--tw-border-opacity:1;border-color:rgb(241 245 249 / var(--tw-border-opacity, 1))}.border-slate-200{--tw-border-opacity:1;border-color:rgb(226 232 240 / var(--tw-border-opacity, 1))}.border-slate-200\/70{border-color:rgb(226 232 240 / 0.7)}.border-slate-200\/80{border-color:rgb(226 232 240 / 0.8)}.border-slate-300{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.bg-amber-50{--tw-bg-opacity:1;background-color:rgb(255 251 235 / var(--tw-bg-opacity, 1))}.bg-amber-50\/70{background-color:rgb(255 251 235 / 0.7)}.bg-blue-50{--tw-bg-opacity:1;background-color:rgb(239 246 255 / var(--tw-bg-opacity, 1))}.bg-blue-50\/60{background-color:rgb(239 246 255 / 0.6)}.bg-blue-50\/70{background-color:rgb(239 246 255 / 0.7)}.bg-blue-600{--tw-bg-opacity:1;background-color:rgb(37 99 235 / var(--tw-bg-opacity, 1))}.bg-emerald-50{--tw-bg-opacity:1;background-color:rgb(236 253 245 / var(--tw-bg-opacity, 1))}.bg-emerald-50\/70{background-color:rgb(236 253 245 / 0.7)}.bg-emerald-600{--tw-bg-opacity:1;background-color:rgb(5 150 105 / var(--tw-bg-opacity, 1))}.bg-indigo-50{--tw-bg-opacity:1;background-color:rgb(238 242 255 / var(--tw-bg-opacity, 1))}.bg-slate-100{--tw-bg-opacity:1;background-color:rgb(241 245 249 / var(--tw-bg-opacity, 1))}.bg-slate-50{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.bg-slate-900{--tw-bg-opacity:1;background-color:rgb(15 23 42 / var(--tw-bg-opacity, 1))}.bg-white{--tw-bg-opacity:1;background-color:rgb(255 255 255 / var(--tw-bg-opacity, 1))}.bg-gradient-to-br{background-image:linear-gradient(to bottom right, var(--tw-gradient-stops))}.from-blue-600{--tw-gradient-from:#2563eb var(--tw-gradient-from-position);--tw-gradient-to:rgb(37 99 235 / 0) var(--tw-gradient-to-position);--tw-gradient-stops:var(--tw-gradient-from), var(--tw-gradient-to)}.to-indigo-600{--tw-gradient-to:#4f46e5 var(--tw-gradient-to-position)}.p-4{padding:1rem}.p-6{padding:1.5rem}.px-2{padding-left:0.5rem;padding-right:0.5rem}.px-2\.5{padding-left:0.625rem;padding-right:0.625rem}.px-3{padding-left:0.75rem;padding-right:0.75rem}.px-3\.5{padding-left:0.875rem;padding-right:0.875rem}.px-4{padding-left:1rem;padding-right:1rem}.px-5{padding-left:1.25rem;padding-right:1.25rem}.px-6{padding-left:1.5rem;padding-right:1.5rem}.px-8{padding-left:2rem;padding-right:2rem}.py-0\.5{padding-top:0.125rem;padding-bottom:0.125rem}.py-1{padding-top:0.25rem;padding-bottom:0.25rem}.py-2{padding-top:0.5rem;padding-bottom:0.5rem}.py-2\.5{padding-top:0.625rem;padding-bottom:0.625rem}.py-3{padding-top:0.75rem;padding-bottom:0.75rem}.py-3\.5{padding-top:0.875rem;padding-bottom:0.875rem}.py-4{padding-top:1rem;padding-bottom:1rem}.py-5{padding-top:1.25rem;padding-bottom:1.25rem}.py-6{padding-top:1.5rem;padding-bottom:1.5rem}.pt-5{padding-top:1.25rem}.text-left{text-align:left}.text-center{text-align:center}.text-2xl{font-size:1.5rem;line-height:2rem}.text-3xl{font-size:1.875rem;line-height:2.25rem}.text-4xl{font-size:2.25rem;line-height:2.5rem}.text-base{font-size:1rem;line-height:1.5rem}.text-lg{font-size:1.125rem;line-height:1.75rem}.text-sm{font-size:0.875rem;line-height:1.25rem}.text-xl{font-size:1.25rem;line-height:1.75rem}.text-xs{font-size:0.75rem;line-height:1rem}.font-bold{font-weight:700}.font-extrabold{font-weight:800}.font-medium{font-weight:500}.font-semibold{font-weight:600}.uppercase{text-transform:uppercase}.leading-relaxed{line-height:1.625}.leading-snug{line-height:1.375}.leading-tight{line-height:1.25}.tracking-wider{letter-spacing:0.05em}.text-amber-500{--tw-text-opacity:1;color:rgb(245 158 11 / var(--tw-text-opacity, 1))}.text-amber-600{--tw-text-opacity:1;color:rgb(217 119 6 / var(--tw-text-opacity, 1))}.text-amber-700{--tw-text-opacity:1;color:rgb(180 83 9 / var(--tw-text-opacity, 1))}.text-blue-600{--tw-text-opacity:1;color:rgb(37 99 235 / var(--tw-text-opacity, 1))}.text-blue-700{--tw-text-opacity:1;color:rgb(29 78 216 / var(--tw-text-opacity, 1))}.text-emerald-400{--tw-text-opacity:1;color:rgb(52 211 153 / var(--tw-text-opacity, 1))}.text-emerald-600{--tw-text-opacity:1;color:rgb(5 150 105 / var(--tw-text-opacity, 1))}.text-emerald-700{--tw-text-opacity:1;color:rgb(4 120 87 / var(--tw-text-opacity, 1))}.text-indigo-500{--tw-text-opacity:1;color:rgb(99 102 241 / var(--tw-text-opacity, 1))}.text-indigo-600{--tw-text-opacity:1;color:rgb(79 70 229 / var(--tw-text-opacity, 1))}.text-slate-400{--tw-text-opacity:1;color:rgb(148 163 184 / var(--tw-text-opacity, 1))}.text-slate-500{--tw-text-opacity:1;color:rgb(100 116 139 / var(--tw-text-opacity, 1))}.text-slate-600{--tw-text-opacity:1;color:rgb(71 85 105 / var(--tw-text-opacity, 1))}.text-slate-700{--tw-text-opacity:1;color:rgb(51 65 85 / var(--tw-text-opacity, 1))}.text-slate-800{--tw-text-opacity:1;color:rgb(30 41 59 / var(--tw-text-opacity, 1))}.text-slate-900{--tw-text-opacity:1;color:rgb(15 23 42 / var(--tw-text-opacity, 1))}.text-transparent{color:transparent}.text-white{--tw-text-opacity:1;color:rgb(255 255 255 / var(--tw-text-opacity, 1))}.opacity-0{opacity:0}.shadow-inner{--tw-shadow:inset 0 2px 4px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:inset 0 2px 4px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-lg{--tw-shadow:0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 10px 15px -3px var(--tw-shadow-color), 0 4px 6px -4px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-md{--tw-shadow:0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 4px 6px -1px var(--tw-shadow-color), 0 2px 4px -2px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-sm{--tw-shadow:0 1px 2px 0 rgb(0 0 0 / 0.05);--tw-shadow-colored:0 1px 2px 0 var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-xl{--tw-shadow:0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);--tw-shadow-colored:0 20px 25px -5px var(--tw-shadow-color), 0 8px 10px -6px var(--tw-shadow-color);box-shadow:var(--tw-ring-offset-shadow, 0 0 #0000), var(--tw-ring-shadow, 0 0 #0000), var(--tw-shadow)}.shadow-blue-500\/20{--tw-shadow-color:rgb(59 130 246 / 0.2);--tw-shadow:var(--tw-shadow-colored)}.shadow-blue-600\/20{--tw-shadow-color:rgb(37 99 235 / 0.2);--tw-shadow:var(--tw-shadow-colored)}.shadow-blue-600\/25{--tw-shadow-color:rgb(37 99 235 / 0.25);--tw-shadow:var(--tw-shadow-colored)}.shadow-emerald-600\/20{--tw-shadow-color:rgb(5 150 105 / 0.2);--tw-shadow:var(--tw-shadow-colored)}.transition{transition-property:color, background-color, border-color, fill, stroke, opacity, box-shadow, transform, filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;transition-property:color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter, -webkit-text-decoration-color, -webkit-backdrop-filter;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.transition-all{transition-property:all;transition-timing-function:cubic-bezier(0.4, 0, 0.2, 1);transition-duration:150ms}.duration-300{transition-duration:300ms}.hover\:border-slate-300:hover{--tw-border-opacity:1;border-color:rgb(203 213 225 / var(--tw-border-opacity, 1))}.hover\:bg-blue-700:hover{--tw-bg-opacity:1;background-color:rgb(29 78 216 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-100:hover{--tw-bg-opacity:1;background-color:rgb(209 250 229 / var(--tw-bg-opacity, 1))}.hover\:bg-emerald-700:hover{--tw-bg-opacity:1;background-color:rgb(4 120 87 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-200:hover{--tw-bg-opacity:1;background-color:rgb(226 232 240 / var(--tw-bg-opacity, 1))}.hover\:bg-slate-50:hover{--tw-bg-opacity:1;background-color:rgb(248 250 252 / var(--tw-bg-opacity, 1))}.focus\:ring-blue-500:focus{--tw-ring-opacity:1;--tw-ring-color:rgb(59 130 246 / var(--tw-ring-opacity, 1))}.active\:scale-95:active{--tw-scale-x:.95;--tw-scale-y:.95;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.active\:scale-\[0\.99\]:active{--tw-scale-x:0.99;--tw-scale-y:0.99;transform:translate(var(--tw-translate-x), var(--tw-translate-y)) rotate(var(--tw-rotate)) skewX(var(--tw-skew-x)) skewY(var(--tw-skew-y)) scaleX(var(--tw-scale-x)) scaleY(var(--tw-scale-y))}.disabled\:pointer-events-none:disabled{pointer-events:none}.disabled\:opacity-40:disabled{opacity:0.4}@media (min-width: 640px){.sm\:inline{display:inline}.sm\:w-auto{width:auto}.sm\:grid-cols-2{grid-template-columns:repeat(2, minmax(0, 1fr))}.sm\:gap-2{gap:0.5rem}.sm\:gap-5{gap:1.25rem}.sm\:p-10{padding:2.5rem}.sm\:p-5{padding:1.25rem}.sm\:p-8{padding:2rem}.sm\:px-6{padding-left:1.5rem;padding-right:1.5rem}.sm\:py-8{padding-top:2rem;padding-bottom:2rem}.sm\:text-2xl{font-size:1.5rem;line-height:2rem}.sm\:text-3xl{font-size:1.875rem;line-height:2.25rem}.sm\:text-4xl{font-size:2.25rem;line-height:2.5rem}.sm\:text-base{font-size:1rem;line-height:1.5rem}.sm\:text-lg{font-size:1.125rem;line-height:1.75rem}.sm\:text-sm{font-size:0.875rem;line-height:1.25rem}.sm\:text-xl{font-size:1.25rem;line-height:1.75rem}}</style></head>
<body class="min-h-screen flex flex-col">

  <!-- Верхня навігаційна панель (у стилі освітніх платформ) -->
  <header class="bg-white border-b border-slate-200 sticky top-0 z-30 shadow-sm">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-blue-600 to-indigo-600 text-white flex items-center justify-center shadow-md shadow-blue-500/20">
          <i class="fa-solid fa-book-open-reader text-lg"></i>
        </div>
        <div>
          <div class="flex items-center gap-2">
            <span class="text-xs font-bold uppercase tracking-wider text-blue-600 bg-blue-50 px-2 py-0.5 rounded-md">8 клас • НУШ (Заболотний)</span>
            <span id="record-badge" class="hidden text-xs font-semibold text-amber-700 bg-amber-50 border border-amber-200 px-2 py-0.5 rounded-md">
              <i class="fa-solid fa-trophy mr-1 text-amber-500"></i>Рекорд: <span id="record-value">0</span>/12
            </span>
          </div>
          <h1 class="text-base sm:text-lg font-bold text-slate-800 leading-tight mt-0.5">
            Укр. література • Тест
          </h1>
        </div>
      </div>

      <!-- Кнопка збереження тесту на пристрій для офлайн-роботи -->
      <button onclick="downloadOfflineTest()" title="Зберегти тест на комп'ютер або телефон" class="inline-flex items-center gap-2 px-3.5 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-emerald-50 text-emerald-700 border border-emerald-200 hover:bg-emerald-100 active:scale-95 transition cursor-pointer">
        <i class="fa-solid fa-download"></i>
        <span>Зберегти файл</span>
      </button>
    </div>
  </header>

  <!-- Спливаюче сповіщення (замість alert) -->
  <div id="toast" class="fixed bottom-5 right-5 z-50 transform transition-all duration-300 pointer-events-none translate-y-24 opacity-0">
    <div class="bg-slate-900 text-white px-4 py-3 rounded-2xl shadow-xl flex items-center gap-3 text-sm font-medium">
      <i class="fa-solid fa-circle-check text-emerald-400 text-base"></i>
      <span id="toast-message">Збережено як Test_UkrLit_8klas_Prosto.html!</span>
    </div>
  </div>

  <!-- Основний контейнер -->
  <main class="flex-grow max-w-4xl w-full mx-auto px-4 sm:px-6 py-6 sm:py-8">

    <!-- ЕКРАН 1: СТАРТОВІ НАЛАШТУВАННЯ -->
    <section id="start-screen" class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 sm:p-10">
      <div class="max-w-2xl mx-auto text-center">
        <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-blue-50 text-blue-600 mb-5">
          <i class="fa-solid fa-graduation-cap text-3xl"></i>
        </div>
        <h2 class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-3">
          Тест з української літератури
        </h2>
        <p class="text-slate-600 text-sm sm:text-base mb-8 leading-relaxed">
          10 легких запитань за творами <strong>Л. Українки</strong>, <strong>В. Дрозда</strong>, <strong>Ю. Винничука</strong> та <strong>Г. Кирпи</strong>.
        </p>

        <!-- Вибір режиму проходження -->
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4 text-left mb-7">
          <button type="button" id="mode-instant-btn" onclick="selectMode('instant')" class="p-4 rounded-2xl border-2 border-blue-600 bg-blue-50/60 transition cursor-pointer relative">
            <div class="flex items-center justify-between mb-1.5">
              <span class="font-bold text-slate-900 text-base flex items-center gap-2">
                <i class="fa-solid fa-bolt text-amber-500"></i> Одразу відповідь
              </span>
              <span id="check-instant" class="w-5 h-5 rounded-full bg-blue-600 text-white flex items-center justify-center text-xs">
                <i class="fa-solid fa-check"></i>
              </span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600">
              Підсвічує правильний варіант одразу після кліку.
            </p>
          </button>

          <button type="button" id="mode-exam-btn" onclick="selectMode('exam')" class="p-4 rounded-2xl border-2 border-slate-200 bg-white hover:border-slate-300 transition cursor-pointer relative">
            <div class="flex items-center justify-between mb-1.5">
              <span class="font-bold text-slate-900 text-base flex items-center gap-2">
                <i class="fa-solid fa-file-pen text-indigo-500"></i> Як на контрольній
              </span>
              <span id="check-exam" class="w-5 h-5 rounded-full border-2 border-slate-300 text-transparent flex items-center justify-center text-xs">
                <i class="fa-solid fa-check"></i>
              </span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600">
              Оцінка 1–12 балів та перевірка в кінці тесту.
            </p>
          </button>
        </div>

        <!-- Перемикач перемішування -->
        <div class="flex items-center justify-center gap-3 mb-8 bg-slate-50 py-3 px-4 rounded-2xl border border-slate-200/70">
          <input type="checkbox" id="shuffle-checkbox" checked="" class="w-5 h-5 rounded text-blue-600 focus:ring-blue-500 cursor-pointer">
          <label for="shuffle-checkbox" class="text-sm font-medium text-slate-700 cursor-pointer select-none">
            Перемішати питання та відповіді
          </label>
        </div>

        <button type="button" onclick="startTest()" class="w-full sm:w-auto px-8 py-4 rounded-2xl bg-blue-600 hover:bg-blue-700 active:scale-[0.99] text-white font-bold text-base sm:text-lg shadow-lg shadow-blue-600/25 transition cursor-pointer inline-flex items-center justify-center gap-2.5">
          <span>Почати тест</span>
          <i class="fa-solid fa-arrow-right"></i>
        </button>
      </div>
    </section>

    <!-- ЕКРАН 2: ПРОХОДЖЕННЯ ТЕСТУ -->
    <section id="quiz-screen" class="hidden space-y-5">

      <!-- Панель прогресу та навігації за номерами запитань -->
      <div class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-4 sm:p-5">
        <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
          <span class="text-xs sm:text-sm font-semibold text-slate-500">
            Питання <strong id="current-q-num" class="text-slate-900">1</strong> з <strong id="total-q-num" class="text-slate-900">10</strong>
          </span>
          <div class="flex items-center gap-2">
            <span id="mode-badge" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-blue-50 text-blue-700">
              Режим: Миттєва перевірка
            </span>
            <button type="button" onclick="reshuffleDuringQuiz()" title="Перемішати питання заново" class="text-xs font-semibold px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-700 transition cursor-pointer inline-flex items-center gap-1">
              <i class="fa-solid fa-shuffle"></i>
              <span class="hidden sm:inline">Перемішати</span>
            </button>
          </div>
        </div>

        <!-- Прогрес-бар -->
        <div class="w-full h-2 bg-slate-100 rounded-full overflow-hidden mb-4">
          <div id="progress-bar" class="h-full bg-blue-600 transition-all duration-300 rounded-full" style="width: 10%;"></div>
        </div>

        <!-- Індикатори номерів запитань (1..10) -->
        <div id="question-nav-pills" class="flex flex-wrap gap-1.5 sm:gap-2 justify-center">
          <!-- Генерується через JS -->
        </div>
      </div>

      <!-- Картка поточного запитання -->
      <div class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
        <div class="mb-2">
          <span id="q-author-tag" class="inline-block text-xs font-bold uppercase tracking-wider text-indigo-600 bg-indigo-50 px-3 py-1 rounded-lg">
            Леся Українка • «Давня весна»
          </span>
        </div>

        <h2 id="q-text" class="text-xl sm:text-2xl font-bold text-slate-900 mb-6 leading-snug">
          Текст запитання...
        </h2>

        <!-- Варіанти відповідей -->
        <div id="options-container" class="space-y-3">
          <!-- Генерується через JS -->
        </div>

        <!-- Блок пояснення (з'являється в режимі "Миттєва перевірка") -->
        <div id="instant-feedback" class="hidden mt-6 p-4 rounded-2xl border text-sm sm:text-base leading-relaxed">
          <div class="flex items-start gap-3">
            <i id="feedback-icon" class="fa-solid fa-circle-info text-xl mt-0.5"></i>
            <div>
              <p id="feedback-title" class="font-bold mb-1">Правильно!</p>
              <p id="feedback-explanation" class="text-slate-700 text-sm">Пояснення...</p>
            </div>
          </div>
        </div>

        <!-- Кнопки навігації (Назад / Далі / Завершити) -->
        <div class="mt-8 pt-5 border-t border-slate-100 flex items-center justify-between gap-3">
          <button type="button" id="prev-btn" onclick="prevQuestion()" class="px-4 py-2.5 rounded-xl border border-slate-200 text-slate-700 font-semibold text-sm hover:bg-slate-50 disabled:opacity-40 disabled:pointer-events-none transition cursor-pointer inline-flex items-center gap-2">
            <i class="fa-solid fa-chevron-left"></i>
            <span>Назад</span>
          </button>

          <div class="flex items-center gap-3">
            <button type="button" id="next-btn" onclick="nextQuestion()" class="px-6 py-2.5 rounded-xl bg-blue-600 hover:bg-blue-700 text-white font-semibold text-sm shadow-md shadow-blue-600/20 transition cursor-pointer inline-flex items-center gap-2">
              <span>Далі</span>
              <i class="fa-solid fa-chevron-right"></i>
            </button>

            <button type="button" id="finish-btn" onclick="finishTest()" class="hidden px-6 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-bold text-sm shadow-md shadow-emerald-600/20 transition cursor-pointer inline-flex items-center gap-2">
              <i class="fa-solid fa-flag-checkered"></i>
              <span>Завершити тест</span>
            </button>
          </div>
        </div>
      </div>
    </section>

    <!-- ЕКРАН 3: РЕЗУЛЬТАТИ ТА РОЗБІР ПОМИЛОК -->
    <section id="result-screen" class="hidden space-y-6">
      <!-- Головна картка результату -->
      <div class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 sm:p-10 text-center">
        <div id="result-emoji-wrap" class="w-20 h-20 rounded-3xl bg-emerald-50 text-emerald-600 flex items-center justify-center mx-auto mb-5 text-4xl shadow-inner">
          <i class="fa-solid fa-award"></i>
        </div>

        <h2 id="result-heading" class="text-2xl sm:text-3xl font-extrabold text-slate-900 mb-2">
          Чудовий результат!
        </h2>
        <p id="result-subtext" class="text-slate-600 text-sm sm:text-base mb-8">
          Ти чудово орієнтуєшся у вивчених творах української літератури.
        </p>

        <!-- Метрики: Оцінка (12 балів), Правильних відповідей, Відсоток -->
        <div class="grid grid-cols-3 gap-3 sm:gap-5 max-w-xl mx-auto mb-8">
          <div class="bg-blue-50/70 border border-blue-100 rounded-2xl p-4">
            <span class="block text-xs font-bold uppercase text-blue-600 mb-1">Оцінка (12-б.)</span>
            <span id="score-12" class="text-3xl sm:text-4xl font-extrabold text-blue-700">12</span>
          </div>
          <div class="bg-emerald-50/70 border border-emerald-100 rounded-2xl p-4">
            <span class="block text-xs font-bold uppercase text-emerald-600 mb-1">Правильно</span>
            <span id="score-raw" class="text-3xl sm:text-4xl font-extrabold text-emerald-700">10/10</span>
          </div>
          <div class="bg-amber-50/70 border border-amber-100 rounded-2xl p-4">
            <span class="block text-xs font-bold uppercase text-amber-600 mb-1">Точність</span>
            <span id="score-percent" class="text-3xl sm:text-4xl font-extrabold text-amber-700">100%</span>
          </div>
        </div>

        <!-- Кнопки дій -->
        <div class="flex flex-wrap items-center justify-center gap-3">
          <button type="button" onclick="restartSameOrder()" class="px-5 py-3 rounded-2xl bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-sm transition cursor-pointer inline-flex items-center gap-2">
            <i class="fa-solid fa-rotate-right"></i>
            <span>Пройти ще раз</span>
          </button>

          <button type="button" onclick="restartShuffled()" class="px-6 py-3 rounded-2xl bg-blue-600 hover:bg-blue-700 text-white font-bold text-sm shadow-lg shadow-blue-600/20 transition cursor-pointer inline-flex items-center gap-2">
            <i class="fa-solid fa-shuffle"></i>
            <span>Перемішати й пройти знову</span>
          </button>

          <button type="button" onclick="goToHome()" class="px-5 py-3 rounded-2xl border border-slate-200 hover:bg-slate-50 text-slate-600 font-semibold text-sm transition cursor-pointer">
            Змінити режим
          </button>
        </div>
      </div>

      <!-- Детальний розбір усіх 10 запитань -->
      <div class="bg-white rounded-3xl shadow-sm border border-slate-200/80 p-6 sm:p-8">
        <h3 class="text-lg sm:text-xl font-bold text-slate-900 mb-5 flex items-center gap-2">
          <i class="fa-solid fa-list-check text-blue-600"></i>
          <span>Перевірка відповідей</span>
        </h3>
        <div id="review-list" class="space-y-4">
          <!-- Генерується через JS -->
        </div>
      </div>
    </section>

  </main>

  <footer class="py-5 text-center text-xs text-slate-400">
    Українська література • 8 клас
  </footer>

  <script>
    // База запитань (10 суперпростих запитань суворо за 4 творами 8 класу НУШ)
    const BASE_QUESTIONS = [
      {
        id: 1,
        author: "Леся Українка • «Давня казка»",
        question: "Від чого відмовився поет?",
        options: [
          "Від придворної слави і багатства",
          "Від дружби з лицарем Бертольдом",
          "Від своєї улюбленої мандоліни",
          "Від життя у рідному місті"
        ],
        correctIndex: 0,
        explanation: "Поет не захотів продавати свій талант за золото і жити в золотій клітці у палаці."
      },
      {
        id: 2,
        author: "Леся Українка • «Давня казка»",
        question: "Як поет допоміг лицарю Бертольду підкорити серце красуні Ізідори?",
        options: [
          "Склав для нього красиву серенаду",
          "Подарував йому дорогий меч",
          "Допоміг виграти лицарський турнір",
          "Написав за нього любовного листа"
        ],
        correctIndex: 0,
        explanation: "Бертольд заспівав під вікном пісню поета, і Ізідора одразу погодилася вийти за нього."
      },
      {
        id: 3,
        author: "Леся Українка • «Давня казка»",
        question: "За що граф Бертольд кинув поета до в'язниці?",
        options: [
          "Бо поет складав пісні про свободу бідних людей",
          "Бо поет вкрав золото з замку",
          "Бо поет образив дружину графа",
          "Бо поет відмовився лікувати графа"
        ],
        correctIndex: 0,
        explanation: "Пісні поета будили народ проти несправедливості, і жадібний граф злякався бунту."
      },
      {
        id: 4,
        author: "Володимир Дрозд • «Білий кінь Шептало»",
        question: "Чого найбільше не любив білий кінь Шептало?",
        options: [
          "Робити важку чорну роботу в упряжці",
          "Бігати на волі по зеленому лугу",
          "Коли конюх Степан його гладив",
          "Купатися у чистій річці"
        ],
        correctIndex: 0,
        explanation: "Шептало вважав себе особливим білим конем, а не звичайною робочою конякою."
      },
      {
        id: 5,
        author: "Володимир Дрозд • «Білий кінь Шептало»",
        question: "Як Шептало знову став чистим і білим під час втечі?",
        options: [
          "Його обмила сильна літня злива",
          "Його вимив конюх Степан із милом",
          "Він вивалявся у свіжому снігу",
          "Він скупався у гірському озері"
        ],
        correctIndex: 0,
        explanation: "Дощ змив із нього весь бруд і пил, і він побачив у калюжі своє справжнє біле відображення."
      },
      {
        id: 6,
        author: "Володимир Дрозд • «Білий кінь Шептало»",
        question: "Чому в кінці твору Шептало спеціально вивалявся в багнюці?",
        options: [
          "Щоб стати сірим, як усі, і повернутися в конюшню",
          "Бо йому стало дуже спекотно на сонці",
          "Бо випадково послизнувся біля дороги",
          "Щоб сховатися від вовків у лісі"
        ],
        correctIndex: 0,
        explanation: "Він злякався самотньої волі й вирішив прикинутися звичайним сірим робочим конем, щоб його не покарали."
      },
      {
        id: 7,
        author: "Юрій Винничук • «Місце для дракона»",
        question: "Чим дракон Грицько відрізнявся від усіх інших драконів?",
        options: [
          "Він їв лише траву та метеликів і писав вірші",
          "Він мав три голови й дихав кригою",
          "Він крав золото і спалював села",
          "Він не вмів літати і жив під водою"
        ],
        correctIndex: 0,
        explanation: "Грицько був добрим романтиком і вегетаріанцем, який нікому не хотів робити зла."
      },
      {
        id: 8,
        author: "Юрій Винничук • «Місце для дракона»",
        question: "Хто першим подружився з драконом Грицьком і навчив його грамоти?",
        options: [
          "Пустельник Онуфрій",
          "Князь Люботин",
          "Лицар Лаврін",
          "Князівна Настасія"
        ],
        correctIndex: 0,
        explanation: "Старий чернець Онуфрій жив у печері поруч, побачив добре серце Грицька й навчив його читати і писати."
      },
      {
        id: 9,
        author: "Юрій Винничук • «Місце для дракона»",
        question: "Чому князь усе одно влаштував бій із добрим драконом?",
        options: [
          "Бо за старим законом переможець дракона мав одружитися з князівною",
          "Бо дракон зруйнував князівський замок",
          "Бо дракон з'їв усіх овець у селі",
          "Бо на князівство напали вороги"
        ],
        correctIndex: 0,
        explanation: "Князю потрібна була показова перемога для традиції, щоб видати дочку заміж за «героя»."
      },
      {
        id: 10,
        author: "Галина Кирпа • «Мій ангел такий маленький…»",
        question: "Яким у вірші показаний ангел-охоронець?",
        options: [
          "Невидимим, тихим і дуже дбайливим другом",
          "Великим і грізним воїном із мечем",
          "Веселим чарівником, який виконує всі бажання",
          "Суворим учителем, який сварить за помилки"
        ],
        correctIndex: 0,
        explanation: "Ангел майже невагомий і непомітний, але він завжди поруч і береже людину від біди."
      }
    ];

    const LETTERS = ["А", "Б", "В", "Г"];

    // Стан додатку
    let selectedMode = "instant"; // 'instant' або 'exam'
    let activeQuestions = [];
    let currentIndex = 0;
    let userAnswers = []; // індекс обраної відповіді для кожного питання або null

    // Ініціалізація при завантаженні сторінки
    window.addEventListener("DOMContentLoaded", () => {
      loadRecord();
    });

    // Завантаження збереженого рекорду з localStorage
    function loadRecord() {
      try {
        const savedRecord = localStorage.getItem("ukrlit8_best_grade");
        if (savedRecord !== null) {
          document.getElementById("record-badge").classList.remove("hidden");
          document.getElementById("record-value").textContent = savedRecord;
        }
      } catch (e) {
        // Ігноруємо помилки доступу до localStorage в ізольованих середовищах
      }
    }

    // Збереження рекорду
    function saveRecord(grade12) {
      try {
        const currentBest = parseInt(localStorage.getItem("ukrlit8_best_grade") || "0", 10);
        if (grade12 > currentBest) {
          localStorage.setItem("ukrlit8_best_grade", String(grade12));
          loadRecord();
        }
      } catch (e) {
        // Ігноруємо, якщо localStorage недоступний
      }
    }

    // Вибір режиму на стартовому екрані
    function selectMode(mode) {
      selectedMode = mode;
      const instantBtn = document.getElementById("mode-instant-btn");
      const examBtn = document.getElementById("mode-exam-btn");
      const checkInstant = document.getElementById("check-instant");
      const checkExam = document.getElementById("check-exam");

      if (mode === "instant") {
        instantBtn.className = "p-4 rounded-2xl border-2 border-blue-600 bg-blue-50/60 transition cursor-pointer relative";
        examBtn.className = "p-4 rounded-2xl border-2 border-slate-200 bg-white hover:border-slate-300 transition cursor-pointer relative";
        checkInstant.className = "w-5 h-5 rounded-full bg-blue-600 text-white flex items-center justify-center text-xs";
        checkExam.className = "w-5 h-5 rounded-full border-2 border-slate-300 text-transparent flex items-center justify-center text-xs";
      } else {
        examBtn.className = "p-4 rounded-2xl border-2 border-blue-600 bg-blue-50/60 transition cursor-pointer relative";
        instantBtn.className = "p-4 rounded-2xl border-2 border-slate-200 bg-white hover:border-slate-300 transition cursor-pointer relative";
        checkExam.className = "w-5 h-5 rounded-full bg-blue-600 text-white flex items-center justify-center text-xs";
        checkInstant.className = "w-5 h-5 rounded-full border-2 border-slate-300 text-transparent flex items-center justify-center text-xs";
      }
    }

    // Функція перемішування масиву (алгоритм Фішера — Єйтса)
    function shuffleArray(arr) {
      const copy = [...arr];
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    // Підготовка питань (з перемішуванням або без)
    function prepareQuestions(shouldShuffle) {
      let cloned = BASE_QUESTIONS.map((q) => {
        if (!shouldShuffle) {
          return { ...q, options: [...q.options] };
        }
        // Перемішуємо варіанти відповідей, зберігаючи правильний індекс
        const indexedOptions = q.options.map((text, idx) => ({
          text,
          isCorrect: idx === q.correctIndex
        }));
        const shuffledOpts = shuffleArray(indexedOptions);
        return {
          ...q,
          options: shuffledOpts.map((o) => o.text),
          correctIndex: shuffledOpts.findIndex((o) => o.isCorrect)
        };
      });

      if (shouldShuffle) {
        cloned = shuffleArray(cloned);
      }
      return cloned;
    }

    // Старт тесту
    function startTest() {
      const shouldShuffle = document.getElementById("shuffle-checkbox").checked;
      activeQuestions = prepareQuestions(shouldShuffle);
      currentIndex = 0;
      userAnswers = new Array(activeQuestions.length).fill(null);

      document.getElementById("mode-badge").textContent =
        selectedMode === "instant" ? "Режим: Миттєва перевірка" : "Режим: Як на контрольній";

      document.getElementById("start-screen").classList.add("hidden");
      document.getElementById("result-screen").classList.add("hidden");
      document.getElementById("quiz-screen").classList.remove("hidden");

      renderQuestion();
    }

    // Перемішування прямо під час проходження
    function reshuffleDuringQuiz() {
      activeQuestions = prepareQuestions(true);
      currentIndex = 0;
      userAnswers = new Array(activeQuestions.length).fill(null);
      renderQuestion();
      showToast("Запитання та варіанти відповідей перемішано!");
    }

    // Відображення поточного запитання
    function renderQuestion() {
      const q = activeQuestions[currentIndex];
      const total = activeQuestions.length;
      const chosen = userAnswers[currentIndex];

      document.getElementById("current-q-num").textContent = currentIndex + 1;
      document.getElementById("total-q-num").textContent = total;
      document.getElementById("q-author-tag").textContent = q.author;
      document.getElementById("q-text").textContent = q.question;

      // Оновлення прогрес-бару
      const answeredCount = userAnswers.filter((a) => a !== null).length;
      const progressPercent = Math.round(((currentIndex + 1) / total) * 100);
      document.getElementById("progress-bar").style.width = `${progressPercent}%`;

      // Оновлення індикаторів номерів питань (1..10)
      renderNavPills();

      // Рендер варіантів відповідей
      const optionsContainer = document.getElementById("options-container");
      optionsContainer.innerHTML = "";

      q.options.forEach((optText, idx) => {
        const btn = document.createElement("button");
        btn.type = "button";

        // Визначення стилів залежно від режиму та чи обрана відповідь
        let cardClass =
          "option-card w-full text-left p-4 sm:p-4.5 rounded-2xl border-2 flex items-center gap-3.5 cursor-pointer ";
        let badgeClass =
          "w-9 h-9 rounded-xl font-bold text-sm flex items-center justify-center shrink-0 transition ";
        let statusIcon = "";

        const isInstantAnswered = selectedMode === "instant" && chosen !== null;

        if (isInstantAnswered) {
          btn.disabled = true;
          cardClass += "cursor-default ";
          if (idx === q.correctIndex) {
            cardClass += "border-emerald-500 bg-emerald-50/80 text-emerald-950";
            badgeClass += "bg-emerald-600 text-white";
            statusIcon = '<i class="fa-solid fa-circle-check text-emerald-600 text-xl ml-auto"></i>';
          } else if (idx === chosen) {
            cardClass += "border-rose-500 bg-rose-50/80 text-rose-950";
            badgeClass += "bg-rose-600 text-white";
            statusIcon = '<i class="fa-solid fa-circle-xmark text-rose-600 text-xl ml-auto"></i>';
          } else {
            cardClass += "border-slate-200 bg-slate-50/60 text-slate-400 opacity-75";
            badgeClass += "bg-slate-200 text-slate-500";
          }
        } else {
          // Режим контрольної або ще не відповіли в миттєвому режимі
          if (idx === chosen) {
            cardClass += "border-blue-600 bg-blue-50/70 text-blue-950 shadow-sm";
            badgeClass += "bg-blue-600 text-white";
          } else {
            cardClass += "border-slate-200 bg-white hover:border-blue-300 text-slate-800";
            badgeClass += "bg-slate-100 text-slate-700";
          }
        }

        btn.className = cardClass;
        btn.innerHTML = `
          <span class="${badgeClass}">${LETTERS[idx]}</span>
          <span class="font-medium text-sm sm:text-base leading-snug">${optText}</span>
          ${statusIcon}
        `;

        if (!isInstantAnswered) {
          btn.onclick = () => handleSelectOption(idx);
        }

        optionsContainer.appendChild(btn);
      });

      // Показ пояснення у режимі миттєвої перевірки
      const feedbackBox = document.getElementById("instant-feedback");
      if (selectedMode === "instant" && chosen !== null) {
        const isRight = chosen === q.correctIndex;
        feedbackBox.classList.remove(
          "hidden",
          "bg-emerald-50",
          "border-emerald-200",
          "bg-rose-50",
          "border-rose-200"
        );
        const icon = document.getElementById("feedback-icon");
        const title = document.getElementById("feedback-title");

        if (isRight) {
          feedbackBox.classList.add("bg-emerald-50", "border-emerald-200");
          icon.className = "fa-solid fa-circle-check text-emerald-600 text-xl mt-0.5";
          title.className = "font-bold text-emerald-900 mb-1";
          title.textContent = "Правильно! Молодець!";
        } else {
          feedbackBox.classList.add("bg-rose-50", "border-rose-200");
          icon.className = "fa-solid fa-circle-exclamation text-rose-600 text-xl mt-0.5";
          title.className = "font-bold text-rose-900 mb-1";
          title.textContent = `Неправильно. Правильна відповідь: ${LETTERS[q.correctIndex]}`;
        }
        document.getElementById("feedback-explanation").textContent = q.explanation;
      } else {
        feedbackBox.classList.add("hidden");
      }

      // Кнопки Назад / Далі / Завершити
      document.getElementById("prev-btn").disabled = currentIndex === 0;

      const nextBtn = document.getElementById("next-btn");
      const finishBtn = document.getElementById("finish-btn");

      if (currentIndex === total - 1) {
        nextBtn.classList.add("hidden");
        finishBtn.classList.remove("hidden");
      } else {
        nextBtn.classList.remove("hidden");
        // Показуємо кнопку "Завершити", якщо вже відповіли на всі 10 питань
        if (answeredCount === total) {
          finishBtn.classList.remove("hidden");
        } else {
          finishBtn.classList.add("hidden");
        }
      }
    }

    // Рендер верхніх кружечків/кнопок навігації по питаннях
    function renderNavPills() {
      const container = document.getElementById("question-nav-pills");
      container.innerHTML = "";

      activeQuestions.forEach((q, idx) => {
        const pill = document.createElement("button");
        pill.type = "button";
        pill.textContent = idx + 1;

        const chosen = userAnswers[idx];
        const isCurrent = idx === currentIndex;

        let cls =
          "w-8 h-8 sm:w-9 sm:h-9 rounded-xl text-xs sm:text-sm font-bold transition cursor-pointer flex items-center justify-center ";

        if (selectedMode === "instant" && chosen !== null) {
          if (chosen === q.correctIndex) {
            cls += isCurrent
              ? "bg-emerald-600 text-white ring-2 ring-offset-2 ring-emerald-600"
              : "bg-emerald-100 text-emerald-800 hover:bg-emerald-200";
          } else {
            cls += isCurrent
              ? "bg-rose-600 text-white ring-2 ring-offset-2 ring-rose-600"
              : "bg-rose-100 text-rose-800 hover:bg-rose-200";
          }
        } else {
          if (isCurrent) {
            cls += "bg-blue-600 text-white shadow-sm";
          } else if (chosen !== null) {
            cls += "bg-blue-100 text-blue-800 hover:bg-blue-200";
          } else {
            cls += "bg-slate-100 text-slate-600 hover:bg-slate-200";
          }
        }

        pill.className = cls;
        pill.onclick = () => {
          currentIndex = idx;
          renderQuestion();
        };
        container.appendChild(pill);
      });
    }

    // Обробка вибору відповіді
    function handleSelectOption(optionIdx) {
      userAnswers[currentIndex] = optionIdx;
      renderQuestion();
    }

    function prevQuestion() {
      if (currentIndex > 0) {
        currentIndex--;
        renderQuestion();
      }
    }

    function nextQuestion() {
      if (currentIndex < activeQuestions.length - 1) {
        currentIndex++;
        renderQuestion();
      }
    }

    // Завершення тесту та підрахунок балів
    function finishTest() {
      const unansweredCount = userAnswers.filter((a) => a === null).length;
      if (unansweredCount > 0) {
        // Перекидаємо на перше невідповідене питання з підказкою
        const firstEmpty = userAnswers.findIndex((a) => a === null);
        currentIndex = firstEmpty;
        renderQuestion();
        showToast(`Залишилось питань без відповіді: ${unansweredCount}. Обери варіант!`);
        return;
      }

      let correctCount = 0;
      activeQuestions.forEach((q, idx) => {
        if (userAnswers[idx] === q.correctIndex) {
          correctCount++;
        }
      });

      const total = activeQuestions.length;
      const percent = Math.round((correctCount / total) * 100);
      // Переведення у шкільну 12-бальну систему (мінімум 1 бал)
      const grade12 = Math.max(1, Math.round((correctCount / total) * 12));

      saveRecord(grade12);

      // Заповнюємо екран результатів
      document.getElementById("score-12").textContent = grade12;
      document.getElementById("score-raw").textContent = `${correctCount}/${total}`;
      document.getElementById("score-percent").textContent = `${percent}%`;

      const heading = document.getElementById("result-heading");
      const subtext = document.getElementById("result-subtext");
      const emojiWrap = document.getElementById("result-emoji-wrap");

      if (grade12 >= 10) {
        heading.textContent = "Відмінний результат! Високий рівень!";
        subtext.textContent = "Ти бездоганно знаєш зміст усіх чотирьох вивчених творів. На уроці буде 12!";
        emojiWrap.className = "w-20 h-20 rounded-3xl bg-emerald-50 text-emerald-600 flex items-center justify-center mx-auto mb-5 text-4xl";
        emojiWrap.innerHTML = '<i class="fa-solid fa-trophy"></i>';
      } else if (grade12 >= 7) {
        heading.textContent = "Добре! Достатній рівень!";
        subtext.textContent = "Гарний результат, але переглянь нижче кілька помилок, щоб завтра отримати 11–12.";
        emojiWrap.className = "w-20 h-20 rounded-3xl bg-blue-50 text-blue-600 flex items-center justify-center mx-auto mb-5 text-4xl";
        emojiWrap.innerHTML = '<i class="fa-solid fa-medal"></i>';
      } else {
        heading.textContent = "Варто ще трохи потренуватися!";
        subtext.textContent = "Переглянь пояснення до кожного питання нижче й натисни «Перемішати й пройти знову».";
        emojiWrap.className = "w-20 h-20 rounded-3xl bg-amber-50 text-amber-600 flex items-center justify-center mx-auto mb-5 text-4xl";
        emojiWrap.innerHTML = '<i class="fa-solid fa-book-open"></i>';
      }

      renderReviewList();

      document.getElementById("quiz-screen").classList.add("hidden");
      document.getElementById("result-screen").classList.remove("hidden");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    // Детальний список розбору відповідей на екрані результатів
    function renderReviewList() {
      const reviewList = document.getElementById("review-list");
      reviewList.innerHTML = "";

      activeQuestions.forEach((q, idx) => {
        const chosen = userAnswers[idx];
        const isCorrect = chosen === q.correctIndex;

        const item = document.createElement("div");
        item.className = `p-4 sm:p-5 rounded-2xl border ${
          isCorrect ? "border-emerald-200 bg-emerald-50/30" : "border-rose-200 bg-rose-50/30"
        }`;

        item.innerHTML = `
          <div class="flex items-start justify-between gap-3 mb-2">
            <div>
              <span class="text-xs font-bold text-slate-500 uppercase">${idx + 1}. ${q.author}</span>
              <h4 class="font-bold text-slate-900 text-base mt-0.5">${q.question}</h4>
            </div>
            <span class="shrink-0 px-2.5 py-1 rounded-lg text-xs font-bold ${
              isCorrect ? "bg-emerald-100 text-emerald-800" : "bg-rose-100 text-rose-800"
            }">
              ${isCorrect ? '<i class="fa-solid fa-check mr-1"></i>Правильно' : '<i class="fa-solid fa-xmark mr-1"></i>Помилка'}
            </span>
          </div>

          <div class="space-y-1.5 text-sm mt-3">
            <p class="${isCorrect ? "text-emerald-800 font-semibold" : "text-rose-700 font-semibold"}">
              Твоя відповідь: ${LETTERS[chosen]}. ${q.options[chosen]}
            </p>
            ${
              !isCorrect
                ? `<p class="text-emerald-800 font-semibold">Правильна відповідь: ${LETTERS[q.correctIndex]}. ${q.options[q.correctIndex]}</p>`
                : ""
            }
            <p class="text-slate-600 text-xs sm:text-sm pt-1.5 border-t border-slate-200/70">
              <i class="fa-solid fa-lightbulb text-amber-500 mr-1"></i> ${q.explanation}
            </p>
          </div>
        `;

        reviewList.appendChild(item);
      });
    }

    function restartSameOrder() {
      currentIndex = 0;
      userAnswers = new Array(activeQuestions.length).fill(null);
      document.getElementById("result-screen").classList.add("hidden");
      document.getElementById("quiz-screen").classList.remove("hidden");
      renderQuestion();
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function restartShuffled() {
      activeQuestions = prepareQuestions(true);
      restartSameOrder();
    }

    function goToHome() {
      document.getElementById("result-screen").classList.add("hidden");
      document.getElementById("quiz-screen").classList.add("hidden");
      document.getElementById("start-screen").classList.remove("hidden");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    // Завантаження поточної сторінки як окремого автономного HTML-файлу для офлайн-використання
    function downloadOfflineTest() {
      try {
        const htmlContent = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
        const blob = new Blob([htmlContent], { type: "text/html;charset=utf-8" });
        const url = URL.createObjectURL(blob);
        const a = document.createElement("a");
        a.href = url;
        a.download = "Test_UkrLit_8klas_Prosto.html";
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);
        URL.revokeObjectURL(url);
        showToast("Збережено як Test_UkrLit_8klas_Prosto.html!");
      } catch (e) {
        showToast("Натисни Ctrl+S (або Cmd+S), щоб зберегти файл.");
      }
    }

    // Показ красивого спливаючого повідомлення
    let toastTimer = null;
    function showToast(msg) {
      const toast = document.getElementById("toast");
      document.getElementById("toast-message").textContent = msg;
      toast.classList.remove("translate-y-24", "opacity-0");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add("translate-y-24", "opacity-0");
      }, 4000);
    }
  </script>

</body></html>
