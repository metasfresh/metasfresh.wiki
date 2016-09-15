these are notes for issue [#370](https://github.com/metasfresh/metasfresh/issues/370)

A Stacktrace with comments, while I try to understand the bug:

        at de.metas.handlingunits.client.terminal.editor.model.impl.HUKeyAttributeStorage.assertNotDisposed(HUKeyAttributeStorage.java:235)
		at de.metas.handlingunits.attribute.storage.impl.AbstractAttributeStorage.getHUAttributeStorageFactory(AbstractAttributeStorage.java:174)
		at de.metas.handlingunits.attribute.storage.impl.AbstractHUAttributeStorage.getStorageQtyOrZERO(AbstractHUAttributeStorage.java:394)
		
        at de.metas.handlingunits.attribute.strategy.impl.LinearDistributionAttributeSplitterStrategy.split(LinearDistributionAttributeSplitterStrategy.java:58)
		-> this one is stateless
		-> IAttributeSplitRequest.getAttributeStorageCurrent() returned the disposed HUKeyAttributeStorage
		
        at de.metas.handlingunits.attribute.propagation.impl.TopDownHUAttributePropagator.propagateToChildren(TopDownHUAttributePropagator.java:163)
		at de.metas.handlingunits.attribute.propagation.impl.TopDownHUAttributePropagator.setValue(TopDownHUAttributePropagator.java:93)
        at de.metas.handlingunits.attribute.propagation.impl.TopDownHUAttributePropagator.propagateValue(TopDownHUAttributePropagator.java:63)
		
        at de.metas.handlingunits.attribute.propagation.impl.TopDownHUAttributePropagator.propagateToChildren(TopDownHUAttributePropagator.java:166)
        at de.metas.handlingunits.attribute.propagation.impl.TopDownHUAttributePropagator.setValue(TopDownHUAttributePropagator.java:93)
        at de.metas.handlingunits.attribute.propagation.impl.TopDownHUAttributePropagator.propagateValue(TopDownHUAttributePropagator.java:63)
		-> TopDownHUAttributePropagator is stateless. it justs sets a value in the given attributeStorage and iterates its children
		
        at de.metas.handlingunits.attribute.storage.impl.AbstractAttributeStorage.setValue(AbstractAttributeStorage.java:705)
        at de.metas.handlingunits.attribute.storage.impl.AbstractAttributeStorage.setValue(AbstractAttributeStorage.java:627)
		--> this very instance contains at least a disposed HUKeyAttributeStorage "leaf".
		--> maybe it's alltogether old, and if we are "lucky" we stumble over the disposed HUKeyAttributeStorage..if we are not lucky, then we get the former/old value in the weightgross field
		-->so, how does disposing of old storages usually work?
		
        at de.metas.handlingunits.attribute.impl.AttributeStorageWeightable.setWeight(AttributeStorageWeightable.java:317)
        at de.metas.handlingunits.attribute.impl.AttributeStorageWeightable.setWeightNet(AttributeStorageWeightable.java:201)
        at org.adempiere.mm.attributes.spi.impl.AbstractWeightAttributeValueCallout.recalculateWeightNet(AbstractWeightAttributeValueCallout.java:256)
        at org.adempiere.mm.attributes.spi.impl.WeightGrossAttributeValueCallout.onValueChanged0(WeightGrossAttributeValueCallout.java:57)
        at org.adempiere.mm.attributes.spi.impl.AbstractWeightAttributeValueCallout.onValueChanged(AbstractWeightAttributeValueCallout.java:103)
        at org.adempiere.mm.attributes.api.impl.AttributeSetCalloutExecutor.executeCallout(AttributeSetCalloutExecutor.java:106)
        at org.adempiere.mm.attributes.api.impl.AttributeSetCalloutExecutor.executeCallout(AttributeSetCalloutExecutor.java:78)
        at de.metas.handlingunits.attribute.storage.impl.CalloutAttributeStorageListener.onAttributeValueChanged(CalloutAttributeStorageListener.java:59)
		
		at de.metas.handlingunits.attribute.storage.impl.CompositeAttributeStorageListener.onAttributeValueChanged(CompositeAttributeStorageListener.java:102)
		-> this one had a weak listeners list! changed it for arraylist!
		-> items are removed by 
		   - AbstractAttributeStorage.removeListener (directly)
		   - HUAttributeSetPropertiesModel.setAttributeStorage(null) (called from HUAttributeSetPropertiesModel.dispose)
		   - also from HUKeyAttributeStorageFactory.onAttributeStorageRemovedFromCache() => HUKeyAttributeStorage is the one that whined about already beeing disposed in our stacktrace
		     - !but! HUKeyAttributeStorage is set to "disposed" only by HUKeyAttributeStorageFactory.onAttributeStorageRemovedFromCache() 
			 - so the HUKeyAttributeStorage that threw the exception is not the one that belonged to *this* CalloutAttributeStorageListener..instead there is another reference further up
			 - note: the cache is cleared by HUKeyFactory.dispose
		-> !! looks like the IAttributeSet which this method is called with is "old" (see further up, this is handed to the TopDownPropagator, and somehwere deep down we have a disposed HUKeyAttributeStorage leaf)!!
		
        at de.metas.handlingunits.attribute.storage.impl.AbstractAttributeStorage.onAttributeValueChanged(AbstractAttributeStorage.java:223)
		-> calls the composite listener with "this". so this is the "old" instance
		
        at de.metas.handlingunits.attribute.storage.impl.AbstractAttributeStorage.access$000(AbstractAttributeStorage.java:78)
        at de.metas.handlingunits.attribute.storage.impl.AbstractAttributeStorage$1.onValueChanged(AbstractAttributeStorage.java:103)
		
        at de.metas.handlingunits.attribute.impl.CompositeAttributeValueListener.onValueChanged(CompositeAttributeValueListener.java:60)
		-> this one has the old AbstractAttributeStorage as a listener
		-> when are old listeners removed?
		   -> CompositeAttributeValueListener.removeAttributeValueListener is called by AbstractAttributeValue.removeAttributeValueListener() which is *never* called at all
		   -> so, the old AbstractAttributeStorage is only disposed when the CompositeAttributeValueListener is
		   -> CompositeAttributeValueListener is only disposed if AbstractAttributeValue is
		   
        at de.metas.handlingunits.attribute.impl.AbstractAttributeValue.setValue(AbstractAttributeValue.java:267)
		-> the old AbstractAttributeStorage is linked to the AbstractAttributeValue and therefore CompositeAttributeValueListener from AbstractAttributeStorage.setInnerAttributeValues()
		
        at de.metas.handlingunits.attribute.propagation.impl.AbstractHUAttributePropagator.setStorageValue(AbstractHUAttributePropagator.java:87)
        at de.metas.handlingunits.attribute.propagation.impl.NoPropagationHUAttributePropagator.propagateValue(NoPropagationHUAttributePropagator.java:67)
        at de.metas.handlingunits.attribute.storage.impl.AbstractAttributeStorage.setValue(AbstractAttributeStorage.java:705)
		-> this one doesn't generally set a value, but fires up the propagator, and in this case (NoPropagationHUAttributePropagator) that means: 
		   * set a value
		   * have AbstractAttributeStorage.onAttributeValueChanged() fired (via CompositeAttributeValueListener etc etc)
		
        at de.metas.handlingunits.attribute.storage.impl.AbstractAttributeStorage.setValue(AbstractAttributeStorage.java:627)
		-> is this the same old AbstractAttributeStorage??
		   => yes it is.
		
        at de.metas.handlingunits.client.terminal.editor.model.impl.HUAttributeSetPropertiesModel$IndexedAttributeStorage.setPropertyValue(HUAttributeSetPropertiesModel.java:722)
		
        at de.metas.handlingunits.client.terminal.editor.model.impl.HUAttributeSetPropertiesModel.setPropertyValue(HUAttributeSetPropertiesModel.java:389)
		-> contains one member IndexedAttributeStorage..could it be stale?
		   * set to null on dispose; when is dipose called? HUAttributeSetPropertiesModel.dispose() is e.g. called by CompositePropertiesPanelModel.dispose() 
					..also whoever created the HUAttributeSetPropertiesModel and handed it to CompositePropertiesPanelModel might call its dispose..but HUEditorModel creates them in loadHUProperties and doesn't keep a reference to them
		   * set to a value on..HUEditorModel.loadHUProperties(), using the given IHUKey's getAttributeSet() result
		
        at de.metas.adempiere.form.terminal.CompositePropertiesPanelModel.setPropertyValue(CompositePropertiesPanelModel.java:302)
		-> impl: getChildModel(propertyName).setPropertyValue(propertyName, value);
		
        at de.metas.adempiere.form.terminal.swing.SwingPropertiesPanel$2.finallyUpdateUI(SwingPropertiesPanel.java:395)
		-> check: 
			* might the SwingPropertiesPanel's CompositePropertiesPanelModel be stale? => the model is only set once, when the 
			* the model member is not final..
			* Question: other Question @teo: in SwingPropertiesPanel.load() .. why don't we always clear propertyName2editors and dispose the editor? => WE actually DO
