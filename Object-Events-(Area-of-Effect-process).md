ToEE uses the Object Event system for handling AoE effects, such as grease, web etc.

In vanilla ToEE, registering an AoE process is done behind the scenes in a hard-coded fashion whenever you apply spell conditions (such as 'sp-grease').

Temple+ allows you to register custom events via python using a new PyObjHandle method `object_event_append`. 
 
Example usage:


    def AuraOfDespairBegin(attachee, args, evt_obj):
        radius_feet = 10.0 + (attachee.radius / 12.0)
        **obj_evt_id = attachee.object_event_append(OLC_CRITTERS, radius_feet)**
        args.set_arg(2, obj_evt_id)
	return 0