The coding style for the editor is as follows:

In the file mapjs-compiled.js there is a list of hotkeys and their associated functions (line 4287)
           ` var hotkeyEventHandlers = {`
                        `'return': 'addSiblingIdea',`
                        `'shift+return': 'addSiblingIdeaBefore',`
                        `'del backspace': 'removeSubIdea',`
                        `'tab insert': 'addSubIdea',`
                        `'left': 'selectNodeLeft',`
                        `'up': 'selectNodeUp',`
                        `'right': 'selectNodeRight',`
                        `'shift+right': 'activateNodeRight',`
                        `'shift+left': 'activateNodeLeft',`
                        `'meta+right ctrl+right meta+left ctrl+left': 'flip',`
                        `'shift+up': 'activateNodeUp',`
                        `'shift+down': 'activateNodeDown',`
                        `'down': 'selectNodeDown',`
                        `'space f2': 'editNode',`
                        `'f': 'toggleCollapse',`
                        `'c meta+x ctrl+x': 'cut',`
                        `'p meta+v ctrl+v': 'paste',`
                        `'y meta+c ctrl+c': 'copy',`
                        `'u meta+z ctrl+z': 'undo',`
                        `'shift+tab': 'insertIntermediate',`
                        `'Esc 0 meta+0 ctrl+0': 'resetView',`
                        `'r meta+shift+z ctrl+shift+z meta+y ctrl+y': 'redo',`
                        `'meta+plus ctrl+plus z': 'scaleUp',`
                        `'meta+minus ctrl+minus shift+z': 'scaleDown',`
                        `'meta+up ctrl+up': 'moveUp',`
                        `'meta+down ctrl+down': 'moveDown',`
                        `'ctrl+shift+v meta+shift+v': 'pasteStyle',`
                        `'Esc': 'cancelCurrentAction'`
                `},`
                `charEventHandlers = {`
                        `'[' : 'activateChildren',`
                        `'{'     : 'activateNodeAndChildren',`
                        `'='     : 'activateSiblingNodes',`
                        `'.'     : 'activateSelectedNode',`
                        `'/' : 'toggleCollapse',`
                        `'a' : 'openAttachment',`
                        `'i' : 'editIcon',`
                        `'b' : 'AnotheropenAttachment'`
                `},`
These also include AnotheropenAttachment, a new functionality experiment for this purpose. 

at line ~2040 in mapjs-compiled.js there is the function declarations, which must match the string given exactly.
        `this.move = function (source, deltaX, deltaY) {
                if (isInputEnabled) {
                        self.dispatchEvent('mapMoveRequested', deltaX, deltaY);
                        analytic('move', source);
                }
        };
        this.resetView = function (source) {
                if (isInputEnabled) {
                        self.selectNode(idea.id);
                        self.dispatchEvent('mapViewResetRequested');
                        analytic('resetView', source);
                }

        };
        this.openAttachment = function (source, nodeId) {
                analytic('openAttachment', source);
                nodeId = nodeId || currentlySelectedIdeaId;
                var node = currentLayout.nodes[nodeId],
                        attachment = node && node.attr && node.attr.attachment;
                if (node) {
                        self.dispatchEvent('attachmentOpened', nodeId, attachment);
                }
        };
        this.AnotheropenAttachment = function (source, nodeId) {
                this.toggleCollapse(source);
                this.openAttachment(source,nodeId);
        };`
In this case we have constructed AnotheropenAttachment to call the toggleCollapse method before opening the attachment payload. 
If the logic required for the wanted functionality will likely fill an entire file. It is customary to dispatch an Event which will be subscribed to by a handler widget.

"attachmentOpened" is subscribed to by the attachmentEditorwidget instance.         `mapModel.addEventListener('attachmentOpened', open);

                open = function (activeIdea, attachment) {
                        var contentType = attachment && attachment.contentType;
                        shader.show();
                        ideaId = activeIdea;
                        element.show();
                        sizeEditor();
                        mapModel.setInputEnabled(false);
                        if (!attachment) {
                                switchToEditMode();
                        } else if (contentType === 'text/html') {
                                editorArea.html(attachment && attachment.content);
                                switchToViewMode();
                        }
                }
`
in the file attachment-editor-widget.js


