Welcome to the pluginRust wiki!
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using UnityEngine;
using Oxide.Core;
using Oxide.Plugins;
using Oxide.Game.Rust.Cui;
using Oxide.Core.Plugins;
using Rust;
using Oxide.Core.Libraries.Covalence;
using System.Collections.Generic;
using System.IO;
using System.Threading.Tasks;

namespace Oxide.Plugins
{
    [Info("authorpic", "Acidix", 0.1)]
    [Description("Log persons who are painting on a board")]

    public class authorpic : RustPlugin
    {
        public static authorpic thisPlugin;

        void CanUpdateSign(BasePlayer player, Signage sign)
        {
            string currentDate = DateTime.Now.ToString("dd/mm/yy HH:mm");
            string nameDateDrawn = currentDate + player.ToString() + "writed a picture";

            File.AppendAllText("C:\\LogAuthorPicture.log", nameDateDrawn + Environment.NewLine);
        }

    }
}
